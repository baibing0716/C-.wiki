# 一、Linux的inti文件
## 1.1 文件格式类型
```
[Unit]
Description=Read required files in advance
DefaultDependencies=false
Conflicts=shutdown.target
Before=shutdown.target
Requires=ureadahead-stop.timer
RequiresMountsFor=/var/lib/ureadahead
ConditionVirtualization=no

[Service]
ExecStart=/sbin/ureadahead -q
# when profiling, give it three minutes after sending SIGTERM to write out the pack file
TimeoutStopSec=3m

[Install]
WantedBy=default.target

[]    节section
k-v   键值对 通过等号表示
#     注释
```
## 1.2 util.h
```
#ifndef _UTIL_MYINIT_TEST
#define _UTIL_MYINIT_TEST
#include <string>
#include <map>
#define NAME_SPACE_START(name) namespace name {
#define NAME_SPACE_END() }

NAME_SPACE_START(INI)

#define REMOVE_SPACE(str) \
    for(auto it=str.begin();it!=str.end();){    \
        if(*it==' ') it=str.erase(it);      \
        else break;                         \
    }

#define INI_FILE_PATH "config.ini"

class IniValue{
public:
    friend class IniHelper;
    IniValue();
    IniValue(const bool val);
    IniValue(const int val);
    IniValue(const char* val);
    IniValue(const std::string val);
    IniValue& operator=(const bool& val);
    IniValue& operator=(const int& val);
    IniValue& operator=(const char* val);
    IniValue& operator=(const std::string& val);
    operator bool() const;
    operator int() const;
    operator std::string() const;
private:
    std::string m_value;
};

class IniHelper{
private:
    std::map<std::string, std::map<std::string, IniValue>> m_map;          // {sectionName, {key, val}};
    std::string m_filePath{INI_FILE_PATH};
public:
    IniHelper();
    IniHelper(const std::string& filePath);
    void saveIniConfig();
    void LogIniConfig() const;
    void setIniConfig(const std::string& sectionName,const std::string& keyName,const std::string& value);
    IniValue getIniConfig(const std::string& sectionName,const std::string& keyName,const std::string& defValue) const;
    bool removeIniConfig(const std::string& sectionName,const std::string& keyName);
protected:
    void loadIniFile();
    void trim(std::string& str);
};

NAME_SPACE_END()
```
## 1.3 util.cpp
```
#include "Util.h"
#include <algorithm>
#include <atomic>
#include <cstring>
#include <cwchar>
#include <exception>
#include <fstream>
#include <ios>
#include <iostream>
#include <iterator>
#include <locale>
#include <map>
#include <ostream>
#include <sstream>
#include <stdlib.h>
#include <streambuf>
#include <string>

NAME_SPACE_START(INI)
IniValue::IniValue()
{

}

IniValue::IniValue(const bool val){
    m_value=val?"true":"false";
}

IniValue::IniValue(const int val){
    m_value=std::to_string(val);
}

IniValue::IniValue(const char* val){
    m_value=val;
}

IniValue::IniValue(const std::string val){
    m_value=val;
}

IniValue& IniValue::operator=(const bool& val){
    IniValue temp(val);
    m_value=temp.m_value;
    return *this;
}

IniValue& IniValue::operator=(const int& val){
    IniValue temp(val);
    m_value=temp.m_value;
    return *this;
}
IniValue& IniValue::operator=(const char* val){
    m_value=val;
    return *this;
}
IniValue& IniValue::operator=(const std::string& val){
    m_value=val;
    return *this;
}

IniValue::operator bool() const{
    return m_value=="true"?true:false;
}

IniValue::operator int() const{
    std::stringstream ss(m_value);
    int res=0;
    ss>>res;
    return res;
}

IniValue::operator std::string() const{
    return m_value;
}

IniHelper::IniHelper(){
    loadIniFile();
}
IniHelper::IniHelper(const std::string& filePath){
    m_filePath=filePath;
    loadIniFile();
}

void IniHelper::saveIniConfig(){
    std::fstream file;
    file.open(m_filePath,std::ios_base::out);
    if(file.fail()) return;
    for(auto it=m_map.begin();it!=m_map.end();it++){  // 外层map的遍历【sectionName】
        std::string sectionName="["+it->first+"]\n";
        file<<sectionName;                            // 通过文件流写入sectionName
        auto keySection = it->second;               
        for(auto key=keySection.begin();key!=keySection.end();key++){  //  遍历k-v的map 通过文件流写入k-v
            std::string keyValue=key->first;
            keyValue.append("=").append(key->second.m_value).append("\n");
            file<<keyValue;
        }
    }
    file.close();
}

void IniHelper::LogIniConfig() const{
    for(auto it=m_map.begin();it!=m_map.end();it++){
        std::string sectionName="["+it->first+"]\n";
        std::cout<<sectionName;
        auto keySection = it->second;
        for(auto key=keySection.begin();key!=keySection.end();key++){
            std::string keyValue=key->first;
            keyValue.append("=").append(key->second.m_value).append("\n");
            std::cout<<keyValue;
        }
    }
}

void IniHelper::setIniConfig(const std::string& sectionName,const std::string& keyName,const std::string& value){
    if(m_map.find(sectionName)==m_map.end()){
        std::map<std::string, IniValue> temp;
        temp[keyName]=value;
        m_map[sectionName]=temp;
    }
    else{
        m_map[sectionName][keyName]=value;
    }
}

IniValue IniHelper::getIniConfig(const std::string& sectionName,const std::string& keyName,const std::string& defValue) const{
    if(m_map.find(sectionName)==m_map.end()) return defValue;
    std::map<std::string, IniValue> mapping=m_map.at(sectionName);
    if(mapping.find(keyName)==mapping.end()) return defValue;
    return mapping[keyName];
}

bool IniHelper::removeIniConfig(const std::string& sectionName,const std::string& keyName){
    try {
        if(m_map.find(sectionName)==m_map.end()) return true;
        auto pos = m_map.at(sectionName).find(keyName);
        if(pos==m_map.at(sectionName).end()) return true;
        m_map.at(sectionName).erase(pos);
        return true;
    } catch (std::exception ex) {
        //std::cout<<ex.what()<<std::endl;
        return false;
    }
}

void IniHelper::loadIniFile(){
    std::fstream file;
    file.open(m_filePath,std::ios_base::in);
    if(file.fail()) return;
    std::string sectionName="",t="";
    while(std::getline(file,t)){
        trim(t);        //去除前后空格
        if(t=="\n"||t=="") continue;
        else if(t[0]=='['){
            sectionName = t.substr(1,t.size()-2);
            std::map<std::string, IniValue> p;
            m_map[sectionName]=p;
        }
        else{
            if(sectionName=="") continue;
            int left=0,right=0,equalPos=0;
            equalPos=t.find("=");
            if(equalPos==std::string::npos) continue;
            std::string keyName="",keyValue="";
            keyName=t.substr(0,equalPos);
            keyValue=t.substr(equalPos+1,t.size()-1-equalPos);
            trim(keyName);
            trim(keyValue);
            m_map[sectionName][keyName]=keyValue;
        }
    }
    file.close();
}

void IniHelper::trim(std::string& str){
    REMOVE_SPACE(str);
    std::reverse(str.begin(), str.end());
    REMOVE_SPACE(str);
    std::reverse(str.begin(), str.end());
}

NAME_SPACE_END()
```
## 1.4 main.cpp测试
```
#include <iostream>
#include <string>
#include "util.h"
using namespace std;
using namespace INI;

int main(){
    const string filename = "config.ini";
    IniHelper file(filename);
    //file.removeIniConfig("localhost", "name");
    const string sectionName = "localhost";
    const string key = "name";
    const string val = "cxn";
    file.setIniConfig(sectionName, key, val);
    file.LogIniConfig();
    file.saveIniConfig();
    return 0;
}
测试结果：
[localhost]
name=cxn
```
# 二、CSV文件的读写
## 2.1 csv文件格式
```
name1,name2,name3,name4,name5,name6         # 列名 （总共6列）
str1,str2,str3,str4,str5,str6               # 横向：一条记录 纵向：每列有多少数据
str1,str2,str3,str4,str5,str6
```
## 2.2 csv文件读
```
(1) 提取整个csv文件的内容，存在vector<string, vector<int>>中
std::vector<std::pair<std::string, std::vector<int>>> read_csv(std::string filename){
    // Reads a CSV file into a vector of <string, vector<int>> pairs where
    // each pair represents <column name, column values>

    // Create a vector of <string, int vector> pairs to store the result
    std::vector<std::pair<std::string, std::vector<int>>> result;

    // Create an input filestream
    std::ifstream myFile(filename);

    // Make sure the file is open
    if(!myFile.is_open()) throw std::runtime_error("Could not open file");

    // Helper vars
    std::string line, colname;
    int val;

    // Read the column names
    if(myFile.good())
    {
        // Extract the first line in the file
        std::getline(myFile, line);

        // Create a stringstream from line
        std::stringstream ss(line);

        // Extract each column name
        while(std::getline(ss, colname, ',')){
            
            // Initialize and add <colname, int vector> pairs to result
            result.push_back({colname, std::vector<int> {}});
        }
    }

    // Read data, line by line
    while(std::getline(myFile, line))
    {
        // Create a stringstream of the current line
        std::stringstream ss(line);
        
        // Keep track of the current column index
        int colIdx = 0;
        
        // Extract each integer
        while(ss >> val){
            
            // Add the current integer to the 'colIdx' column's values vector
            result.at(colIdx).second.push_back(val);
            
            // If the next token is a comma, ignore it and move on
            if(ss.peek() == ',') ss.ignore();
            
            // Increment the column index
            colIdx++;
        }
    }

    // Close file
    myFile.close();

    return result;
}

int main() {
    // Read three_cols.csv and ones.csv
    std::vector<std::pair<std::string, std::vector<int>>> three_cols = read_csv("three_cols.csv");
    std::vector<std::pair<std::string, std::vector<int>>> ones = read_csv("ones.csv");

    // Write to another file to check that this was successful
    write_csv("three_cols_copy.csv", three_cols);
    write_csv("ones_copy.csv", ones);
    
    return 0;
}
(2) 提取一行的时候以“,”作为分隔符， 单词存在row中，每个单词的row存在一个content的二维向量中
vector<vector<string>> content;
vector<string> row;
string line, word;

fstream file (filename, ios::in);
if(file.is_open())
{
    while(getline(file, line))      // 提取一行
    {
        row.clear();                // 把row的容器清空，只存当前行的数据

        stringstream str(line);     // 当string转换字符串流

        while(getline(str, word, ',')) // 解析字符串流以","分割成各个word
            row.push_back(word);
        content.push_back(row);     // 把当前row存在二维向量content中
    }
}else {
    cout<<"Could not open the file\n";
}

for(int i=0;i<content.size();i++)
{
    for(int j=0;j<content[i].size();j++)
    {
        cout<<content[i][j]<<" ";
    }
    cout<<"\n";
}	
```
## 2.3 csv文件写
```
(1) 按照列名 写入一列数据
#include <string>
#include <fstream>
#include <vector>
void write_csv(std::string filename, std::string colname, std::vector<int> vals)
{
    std::ofstream myFile(filename);     
    // Send the column name to the stream
    myFile << colname << "\n";
     
    // Send data to the stream
    for(int i = 0; i < vals.size(); ++i)
    {
        myFile << vals.at(i) << "\n";
    }
     
    // Close the file
    myFile.close();
}
（2）同时对多列写入多行数据
void write_csv(std::string filename, std::vector<std::pair<std::string, std::vector<int>>> dataset)
{
    std::ofstream myFile(filename);    
    // Send column names to the stream
    for(int j = 0; j < dataset.size(); ++j)
    {
        myFile << dataset.at(j).first;
        if(j != dataset.size() - 1) myFile << ","; // No comma at end of line
    }
    myFile << "\n";
    
    // Send data to the stream
    for(int i = 0; i < dataset.at(0).second.size(); ++i)
    {
        for(int j = 0; j < dataset.size(); ++j)
        {
            myFile << dataset.at(j).second.at(i);
            if(j != dataset.size() - 1) myFile << ","; // No comma at end of line
        }
        myFile << "\n";
    }
    
    // Close the file
    myFile.close();
}

测试：
    std::vector<int> vec1(100, 1);
    std::vector<int> vec2(100, 2);
    std::vector<int> vec3(100, 3);

    std::vector<std::pair<std::string, std::vector<int>>> vals = {{"列名1", vec1}, {"列名2", vec2}, {"列名3", vec3}};

    write_csv("write_cols_2.csv", vals);

    write_csv("write_cols_1.csv", "列名", vec1); 
```
## 2.4 csv文件测试

# 三、yaml文件的读写

# 四、Json文件读写

# 五、XML文件读写

# 六、protobuff的二进制文件读写 或者通用的二进制文件读写

# 七、普通的txt文件的读写