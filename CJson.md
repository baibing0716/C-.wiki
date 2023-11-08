# 1. CJson
## 1.1 CJson库使用方式
```
在thirtyparty目录下 添加 cJSON.h 和 cJSON.c

（1）编程中添加cJson.h即可 （2） 编译时连同cJSON.c一起进行编译
```
## 1.2 Json格式文件主要为了存储key-value的数据
### 1.2.1 CJson涉及的数据类型
```
/* cJSON Types: */
#define cJSON_Invalid (0)                                                                                 cJSON_IsInvalid(item)
#define cJSON_False  (1 << 0)                  BOOL                                                       cJSON_IsFalse(item)
#define cJSON_True   (1 << 1)                                                                             cJSON_IsTrue(item)
#define cJSON_NULL   (1 << 2)                  NULL                                                       cJSON_IsNULL(item)
#define cJSON_Number (1 << 3)                  Number                                                     cJSON_IsNumber(item)
#define cJSON_String (1 << 4)                  String                                                     cJSON_IsString(item)
#define cJSON_Array  (1 << 5)                  数组           {"love": ["c","c++","python","java"]}       cJSON_IsArray(item)
#define cJSON_Object (1 << 6)                  对象           {"name":"Ami", "address":"上海"}             cJSON_IsObject(item)      
#define cJSON_Raw    (1 << 7) /* raw json */                                                              cJSON_IsRaw(item)
```
### 1.2.2 CJSON中唯一的数据结构
```
typedef struct cJSON
{    
    struct cJSON *next;         // 数组链 数组对象链 对象链 next(遍历时用)
    struct cJSON *prev;         // 数组链 数组对象链 对象链 prev(遍历时用)
    struct cJSON *child;        // 数组链 对象链中指向子数组 子对象的指针（嵌套）
              
    int type;                   // 当前对象的类型
    char *string;               // key
    char *valuestring;          // value
    
    int valueint;               // 存储int类型值，但不建议使用
    double valuedouble;         // 存储double类型值
} cJSON;
```
# 二、CJson API
## 2.1 将字符串序列化为Json
```
// 返回当前CJSON库的版本
(const char*) cJSON_Version(void);

/*
     作用：将一个JSON字符串，按照cJSON结构体的结构序列化整个数据包，并在堆中开辟一块内存存储cJSON结构体

     参数：常量字符串

     返回值：成功返回一个指向内存块中的cJSON的指针，失败返回NULL
*/
cJSON* cJSON_Parse(const char *value);

/*
     作用：释放位于堆中cJSON结构体内存。

     返回值：无

     注意：在使用cJSON_Parse()获取cJSON指针后，若不再使用了，则需要调用cJSON_Delete()对其释放，否则会导致内存泄漏。
*/
(void) cJSON_Delete(cJSON *c);
```
## 2.2 Read接口
```
// 数组元素的个数
(int) cJSON_GetArraySize(const cJSON *array);

// 根据Index获取数组的元素 CJson
(cJSON *) cJSON_GetArrayItem(const cJSON *array, int index);

// 根据Key获取对象的元素（区分大小写）  CJson
(cJSON *) cJSON_GetObjectItem(const cJSON * const object, const char * const string);

// 根据Key获取对象的元素（不区分大小写） CJSon
(cJSON *) cJSON_GetObjectItemCaseSensitive(const cJSON * const object, const char * const string);

// 根据key获取对象的值 bool
(cJSON_bool) cJSON_HasObjectItem(const cJSON *object, const char *string);

// 错误输出
(const char *) cJSON_GetErrorPtr(void);
------------------------------------------------------------------------------------------
// 根据Item key取出对应的Value 返回值char*
(char *) cJSON_GetStringValue(const cJSON * const item);

// 根据Item key取出对应的Value 返回值double类型
(double) cJSON_GetNumberValue(const cJSON * const item);
------------------------------------------------------------------------------------------
```
## 2.3 Write接口
### 2.3.1 WriteItem接口
```
----------------------------------------CJSON原有的数据类型----------------------------------------
(cJSON *) cJSON_CreateNull(void);
(cJSON *) cJSON_CreateTrue(void);
(cJSON *) cJSON_CreateFalse(void);
(cJSON *) cJSON_CreateBool(cJSON_bool boolean);
(cJSON *) cJSON_CreateNumber(double num);
(cJSON *) cJSON_CreateString(const char *string);

(cJSON *) cJSON_CreateRaw(const char *raw);
(cJSON *) cJSON_CreateArray(void);              
(cJSON *) cJSON_CreateObject(void);
----------------------------------------CJSON原有的数据类型----------------------------------------
-----------------------------------------String数据类型-------------------------------------------
// string中递归创建string
(cJSON *) cJSON_CreateStringReference(const char *string);
-----------------------------------------String数据类型-------------------------------------------
------------------------------------------Array数据类型-------------------------------------------
// 创建不同类型的数组
(cJSON *) cJSON_CreateIntArray(const int *numbers, int count);
(cJSON *) cJSON_CreateFloatArray(const float *numbers, int count);
(cJSON *) cJSON_CreateDoubleArray(const double *numbers, int count);
(cJSON *) cJSON_CreateStringArray(const char *const *strings, int count);

// 递归创建子数组
(cJSON *) cJSON_CreateArrayReference(const cJSON *child);

// 添加item到数组中
(cJSON_bool) cJSON_AddItemToArray(cJSON *array, cJSON *item);

// 添加item到子数组
(cJSON_bool) cJSON_AddItemReferenceToArray(cJSON *array, cJSON *item);

// 从数组中删除item
(cJSON *) cJSON_DetachItemFromArray(cJSON *array, int which);
(void) cJSON_DeleteItemFromArray(cJSON *array, int which);
------------------------------------------Array数据类型-------------------------------------------
------------------------------------------Object数据类型------------------------------------------
// object嵌套创建object
(cJSON *) cJSON_CreateObjectReference(const cJSON *child);

(cJSON_bool) cJSON_AddItemReferenceToObject(cJSON *object, const char *string, cJSON *item);

// 添加item到Object中
(cJSON_bool) cJSON_AddItemToObject(cJSON *object, const char *string, cJSON *item);

// 从obj中删除key对应的item
(cJSON *) cJSON_DetachItemFromObject(cJSON *object, const char *string);

(void) cJSON_DetachItemFromObject(cJSON *object, const char *string);
------------------------------------------Object数据类型------------------------------------------
```
## 2.4 简化Write接口
```
// 上面的接口 需要先创建item，再添加；如下的接口实现是创建并添加
(cJSON*) cJSON_AddNullToObject(cJSON * const object, const char * const name);

(cJSON*) cJSON_AddTrueToObject(cJSON * const object, const char * const name);

(cJSON*) cJSON_AddFalseToObject(cJSON * const object, const char * const name);

(cJSON*) cJSON_AddBoolToObject(cJSON * const object, const char * const name, const cJSON_bool boolean);

(cJSON*) cJSON_AddNumberToObject(cJSON * const object, const char * const name, const double number);

(cJSON*) cJSON_AddStringToObject(cJSON * const object, const char * const name, const char * const string);

(cJSON*) cJSON_AddRawToObject(cJSON * const object, const char * const name, const char * const raw);

(cJSON*) cJSON_AddObjectToObject(cJSON * const object, const char * const name);

(cJSON*) cJSON_AddArrayToObject(cJSON * const object, const char * const name);
```
## 2.5 set接口和update接口
```
-------------------------------------------------------------------------------------
// 函数宏 设置bool类型的值
cJSON_SetBoolValue(cJSON *object, bool Value)

// 函数宏 设置int类型的值
cJSON_SetIntValue(cJSON *object, int number)

// 函数宏 设置double类型的值
cJSON_SetNumberValue(cJSON *object, double number)

// 函数宏 设置string类型的值
cJSON_SetValuestring(cJSON *object, const char *valuestring)
-------------------------------------------------------------------------------------
// 通过index更新数组元素的值
(cJSON_bool) cJSON_InsertItemInArray(cJSON *array, int which, cJSON *newitem);

// 通过父级指针修改item
(cJSON_bool) cJSON_ReplaceItemViaPointer(cJSON * const parent, cJSON * const item, cJSON * replacement);

// 通过index替换数组元素的值
(cJSON_bool) cJSON_ReplaceItemInArray(cJSON *array, int which, cJSON *newitem);

// 通过key替换Object中item（区分大小写）
(cJSON_bool) cJSON_ReplaceItemInObject(cJSON *object,const char *string,cJSON *newitem);

(cJSON_bool) cJSON_ReplaceItemInObjectCaseSensitive(cJSON *object,const char *string,cJSON *newitem);
```
## 2.6 CJSon的打印接口
```
// 将cJSON实体转化为文本以进行传输/存储
(char *) cJSON_Print(const cJSON *item);

// 将cJSON实体转化为文本以进行传输/存储(不设置任何格式)
(char *) cJSON_PrintUnformatted(const cJSON *item);

// 使用缓冲策略将cJSON转化为文本， prebuffer表示对最终size的猜测， fmt = 0 未格式化  fmt = 1格式化
(char *) cJSON_PrintBuffered(const cJSON *item, int prebuffer, cJSON_bool fmt);

// 使用已在内存中分配的给定长度的缓冲区将cJSON实体转化为文本
(cJSON_bool) cJSON_PrintPreallocated(cJSON *item, char *buffer, const int length, const cJSON_bool format);

// 删除cJSON实体和所有子实体
(void) cJSON_Delete(cJSON *item);
```
# 三、 实例
## 3.1 read Json文件
```
// 编译的时候需要把cJson.c也加进去
#include <stdio.h>
#include <string.h>
#include "cJSON.h"
 
int main (int argc, char **argv)
{
    char resolve_buf[] =  "{\"method\":\"thing.service.property.set\",  \
\"id\":\"412505849\",  \
\"LightSwitch\":1,  \
\"version\":\"1.0.0\"}";
    cJSON *json = NULL;
    cJSON *json_val = NULL;
    cJSON *json_timestamp = NULL;
 
    printf("%s\n", resolve_buf);
    json = cJSON_Parse(resolve_buf);                        // 把buff内容存入cJSON对象并返回root节点
    if (NULL == json)
    {   
        printf("cJSON_Parse error:%s\n", cJSON_GetErrorPtr());
    }   
 
    json_val = cJSON_GetObjectItem(json, "LightSwitch");    // 根据key获取val
    if (cJSON_Number == json_val->type)                     // 判断val的类型
    {   
        printf("LightSwitch:%d\n", json_val->valueint);
    }   
 
    cJSON_Delete(json);
    return 0;
}
```
## 3.2 write Json文件
```
#include <stdio.h>
#include <stdlib.h>
#include "cJSON.h"

int main(int argc, char **argv)
{
    char *cjson_str = NULL;
    cJSON * root =  cJSON_CreateObject();
    cJSON * item =  cJSON_CreateObject();
    cJSON * next =  cJSON_CreateObject();

    // 添加并创建 第一个参数可以体现出层级关系
    cJSON_AddItemToObject(root, "root", cJSON_CreateNumber(0)); //根节点下添加
    cJSON_AddItemToObject(root, "method", cJSON_CreateString("thing.service.property.set"));
    cJSON_AddItemToObject(root, "id", cJSON_CreateString("412505849"));
    cJSON_AddItemToObject(root, "params", item);                      //外部item
    cJSON_AddItemToObject(item, "LightSwitch", cJSON_CreateNumber(1));//item内部嵌套键值

    cJSON_AddItemToObject(root, "version", cJSON_CreateString("1.0.0"));
 
    cjson_str = cJSON_Print(root);
    printf("first json:\n%s\n", cjson_str);
    free(cjson_str);

    cJSON_AddStringToObject(next, "number", "13423452334");
    cJSON_AddNumberToObject(next, "age", 35);
    cJSON_AddBoolToObject(next, "man", 1); 

    cjson_str = cJSON_Print(next);
    printf("second json:\n%s\n", cjson_str);
    free(cjson_str);
 
    cJSON_Delete(root);
    cJSON_Delete(next);
    return 0;
}
```