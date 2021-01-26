# 1 Query Language

# 2 Data Visualisation

# 1 Query Language  
## 1.1 Query Examples  
page: 18、content:"sport"  

## 1.1 Key Concept   
An index just like a table in SQLServer.
An index includes multiple fields (field name, field value).
 

## 1.2 Wildcard Searches （通配符）   
* ? looks for the single character     
`helloworl?  `     
* \* looks for 0 or more characters    
`*ja*e `   



## 1.3 Boolean Operators (AND, +, OR, NOT, -, >)      
* muscle和easy必须同时存在  
`muscle AND easy`  
* muscle或easy存在     
`muscle OR easy `  
* muscle存在easy不存在,注意NOT前面必须有    
`muscle NOT easy`    
* must contain the term or phrase after +,  cannot contain the term or phrase after -    
must contain life，cannot contain lies     
`+life -lies`   
* \>     
`customerid>25   ` 

## 1.4 Fuzzy Searches  (搜索一些拼写错误的单词)
Use the tilde, "~", symbol at the end of a Single word Term. 
search for a term similar in spelling to "roam", say "roma".   
0.8 is the required similarity. The value is between 0 and 1, with a value closer to 1 only terms with a higher similarity will be matched. The default value is 0.5.   
`roam~`  
`roam~0.8`  

## 1.5 Proximity Searches (~被隔开多少个单词或顺序不同的单词) 
Use the tilde, "~", symbol at the end of a Phrase.   
search for a "apache" and "jakarta" within 10 words of each other. (两个单词间的单词数量<=10) 
`"jakarta apache"~10  `
 
## 1.6 Range Searches
* inclusive of the upper and lower bounds  
`mod_date:[20020101 TO 20030101] `  
* exclusive of the upper and lower bounds  
`title:{Aida TO Carmen}`  
 find the field value for titles are between Aida and Carmen, but not including Aida and Carmen.  
## 1.7 Field Grouping
To search for a title that contains both the word "return" and the phrase "pink panther"  
`title:(+return +"pink panther") ` 

## 1.8 Escaping Special Characters 转意字符
use the \ before the characters： \+ - && || ! ( ) { } [ ] ^ " ~ * ? : \   

search for (1+1):2, use the query:   
`\(1\+1\)\:2`

## 1.9 Boosting a Term
use the symbol "^" with a boost factor (a number >0) at the end of the term
The higher the boost factor, the more relevant the term will be.   
找到jakarta出现次数更多的  
`jakarta^4 apache`  
`"jakarta apache"^4 "Apache Lucene"`    
   
# 2 Query Language
## 2.1 Key Concept 

Open an index  
Click 'Discover', we can see all data (field, value, field type) in this index.   
search box：查询语句  
show dates: select 时间区间    
![search bar](https://github.com/juanchencs/images/blob/main/kibana1.PNG)  
Click 'Management' and then 'index patterns', we can see all fields and associated types.   


Management---index patterns---create index pattern---define index pattern---next step---create index pattern---
 
 
 