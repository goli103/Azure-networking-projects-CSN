# Checkpoint1 Submission
 - **COURSE INFORMATION:CSN400**
 - **STUDENT’S NAME: Golnaz Rastegarpanah**
 - **STUDENT'S NUMBER:173480211**
 - **GITHUB USER_ID: 173480211-myseneca**
 - **TEACHER’S NAME: Atoosa Nasiri**

-----
### Table of Contents

   - [My image](#my-image)
   - [Single line code snippet](#single-line-code-snippet)
   - [Multi line code snippet-python](#multi-line-code-snippet---python)
   - [Multi line code snippet-bash](#multi-line-code-snippet---bash)
   - [Sample json objects](#sample-json-object)
   - [Sample table](#sample-table)
   - [Sample hyperlink](#sample-hyperlink)
----
### My Image 
- This is the the screenshot of collaboration Invitation Acceptance by my professor. 

<img src="./accept-collaboration-.jpg"
     alt="collaboration screenshot"
     title="collaboration image embeded"
     style="float: left; margin-right: 10px;" />
     
----
### Single line code snippet

 - This is my single line snippet `square = number ** 2` 
---- 
### Multi line code snippet - python 
- This is my multi line snippet
``` python
a = ['blue', 'green', 'orange', 'purple', 'yellow']
b = [3, 2, 5, 4, 1]
#Use list comprehensions to sort these lists
sortedList =  [val for (_, val) in sorted(zip(b, a), key=lambda x: \
          x[0])
```
### Multi line code snippet - bash 
```bash
# Define shell function
check_process() {
	echo "Checking if process $1 exists..."
	[ "$1" = "" ]  && return 0
	PROCESS_NUM=$(ps -ef | grep "$1" | grep -v "grep" | wc -l)
	if [ $PROCESS_NUM -ge 1 ];
	then
	        return 1
	else
	        return 0
	fi
}
```
---- 
### Sample json object

- This is the sample `json`Object
```json 
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```
----
### Sample table

- This is the sample Table embeded 

| Course ID | CourseName | prerequisite|
|-|-|-|
| 123 | CSN400 | CSN305 | 
| 320 | CSN405 | CSN205 |
----
### Sample hyperlink

This is the sample hyperlink and reference links used .
- [Text formatting toolbar](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github#enabling-fixed-width-fonts-in-the-editor)
   
- [Json Example](https://json.org/example.html)
   
- [13 Python Snippets You Need to Know](https://builtin.com/data-science/python-code-snippets)

- [10 useful shell script code snippets | Linux](https://kedar.nitty-witty.com/blog/10-useful-shell-script-code-snippets-linux)
----
