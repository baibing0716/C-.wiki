# stringstream流
## 1. stringstream流的作用
```
头文件：#include <sstream>

(1) 数据类型转换

(2) 数据的格式化（序列化和反序列化）

(3) 字符串的拼接、分割（按照特定字符）

(4) 进制转换、保留小数位数等

使用的注意点：
 
   多次使用同一个stringstream变量时需要在每次使用前进行清空，优先使用stringstream.str("");
 
   
```
## 2. stringstream实现类型转换
```
stringstream sstream;                       # (1)空的stream流 (2) 声明的时候就初始化构造----仅限于传入的对象参数类型为string
string ans = "";                            # 转换后的类型
int val = 1000;                             # 转换前的类型

sstream << val;                             
sstream >> ans;

cout << "ans = " << ans << endl;               
```
<hr/>

## 3. stringstream实现序列化、反序列化
```
序列化：通过先序遍历建立二叉树的序列化，写入一个文件中，把int转化为string; (空子树用"#"表示)

反序列化：读取文件中字符串 遇到#就停止递归构造，把string转化为int;

struct TreeNode {
   int val;
   TreeNode* left;
   TreeNode* right;
   TreeNode(int mval) : val(mval), right(nullptr), left(nullptr){}
};

class Solution {
public:
   bool first;
   
   template<typename output_type, typename input_type> 
   output_type convert(const input_type& val) {
       stringstream ss;
       ss << val;
  
       output_type oval;
       ss >> oval;
       return oval;
   }

   void preOrder(TreeNode* root, string& s) {
       if (root) {
           string tmp = convert<string>(root->val);
           if (!first) 
               s += " " + tmp;
           else {
               first = false;
               s += tmp;
           }
           preOrder(root->left, s);
           preOrder(root->right, s);
       } else {
           if (first) 
               s += '#'
           else {
               first = false;
               s += " #";
           }
       }
   }

   void buildTree(TreeNode*& t, string s) {
       stringstream ss;
       ss << s;
       if (s = '#') return;
       int val = convert(s);
       t = new TreeNode(val);
       buildTree(t->left);
       buildTree(t->right);
   }
   
   string serialize(TreeNode* root) {
       string ans;
       first = true;
       pre_order(root, ans);
       return ans;
   }
   TreeNode* deserialize(string data) {
       TreeNode* t = nullptr;
       buildTree(t, data);
       return t;
   }
};
```
## 4. stringstream实现字符串的分割、拼接
### 4.1 字符串的拼接
```
stringstream sstream;                       # 空字符串流

sstream << "first" << " " << "string,"; 
sstream << " second string";

cout << "Result: " << sstream.c_str() << endl;

// 清空sstream
sstream.str("");
sstream << "third string";
cout << "After clear, Result: " << sstream.c_str() << endl;

输出结果：
Result: first string, second string
After clear, Result: third string

假定不清空sstream流或者采用clear的方式输出结果如下：
Result: first string, second string
After clear, Result: first string, second stringthird string
```
### 4.2 字符串分割成单个word 可以用于默认被空格、制表符等分割的字符串
```
string srcStr = "I am handsome boy.";
stringstream stream(srcStr);
string s;
while (stream >> s) {                           # 取出的每一个s都是一个单独的word （源串的默认分割符为空格）
    cout << s << endl;
}

输出结果：
I
am
handsome
boy.
```
### 4.3 字符串按照特定字符进行分割---------通常结合getline一起使用
```
stringstream sstream;
string srcstr = "This,is,a,test";
sstream << srcstr;
vector<string> v;
string tmp;

while (getline(sstream, tmp, ',')) {
    v.push_back(tmp);
}
for (const auto& e : v) {
        cout << e << endl;
}
输出结果：
This
is
a
test
```
###
<hr/>

# 5. stringstream进行进制转换及设定输出的格式
## 5.1 十进制转十六进制（int）
```
    int i = 20;
    stringstream ss;

    ss << std::hex << i;                        // std::dec 十六进制 转 十进制

    string res(ss.str());
    cout << res << endl;  
输出结果：
14
```
## 5.2 用setfilling和setw设置 输出数值的长度，补齐前面缺少的0
```
    int i = 20;
    stringstream ss;

    ss << std::setfill('0') << std::setw(sizeof(int) * 2) << std::hex << i;

    string res(ss.str());
    cout << res << endl;
    return 0;

输出结果：
00000014
```
## 5.2 流控制
```
std::setw ：需要填充多少个字符,默认填充的字符为' '空格

std::setfill：设置std::setw将填充什么样的字符，如:std::setfill('*')

std::setbase(n)：将输出数据转换为n进制

std::setprecision()：控制输出流显示浮点数的数字个数，C++默认的流输出数值有效位是6, 通常在这之前先设置std::fixed()
```