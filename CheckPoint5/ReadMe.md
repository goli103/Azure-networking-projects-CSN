
## **Checkpoint5 Submission**

   - **COURSE INFORMATION:CSN400**
   - **STUDENT’S NAME: Golnaz Rastegarpanah**
   - 
   -


### Table of Contents

 - [Part A - Containerize an application](#part-a---containerize-an-application)
- [Part B - Share the application](#part-b---share-the-application)
- [Part C - Persist the DB](#part-c---persist-the-db)
- [Part D - Multi container apps](#part-d---multi-container-apps)


## Part A - Containerize an application 
   
### **Questions**

<details>
<summary><b>Answer to questions 1-9</b></summary>

- **Question1:** "If you run `docker build -t getting-started .` for a second time, the build time will be different from first time, why? Why the number of steps are also different? "

```the first time docker is creating the image in the second it has the image and dockers knows that we already have created the same image so it is much faster``` 



- **Question2:** What does `-t` flag do? If you do not use it what is the error? embed the error in your answer.
   
```-t tags  as the latest build and it is the argument needed to be  with build command  ```

``` markdown
 docker build  getting-started

ERROR: "docker buildx build" requires exactly 1 argument.
See 'docker buildx build --help'.

Usage:  docker buildx build [OPTIONS] PATH | URL | -

Start a build

```
- **Question3:**" Run `docker build -t getting-started .` a few times and then run `docker image ls` to get the list of your images, why do you still one image listed even though you have tried building image many times?"
  
 _since we have not changed any thing  it gets the information of the image is the same therefore no new image is created_~. 
  


- **Question4:** "What are `-d` and `-p` flags? What does each flag do? Start another `git bash` or `wsl` terminal and run `docker run -p 1000:3000 getting-started`in it, Notice that `-d` is missing. What is the output?Embed it in your submission. Explain why this happened?"

```
 docker run -p 1000:3000 getting-started
Using sqlite database at /etc/todos/todo.db
Listening on port 3000

```

_-d flag stands for "detached mode" and is used to run a Docker container in the background and -p flag allows the  mapping of ports between the container and the host, when -d flag is omitted, the container runs in the foreground._


  Where as 

```markdown

 docker run -dp 127.0.0.1:3000:3000 getting-started

2a90ef489a080d3fd1ad5c07bf3fbb709fd8325d7866a078ca461dcfe24a6f5b
```

- **Question5:** "The previous question has created a new container with your app running in it. Which port in localhost must be used to reach it?" _3000_


- **Question6:** "Run `docker ps` and embed the output in your answer. If you have completed previous questions, you should have at least two containers running in your system. What is their difference? Can you explain how and why this was necessary?"
  
```
docker ps
CONTAINER ID   IMAGE             COMMAND                  CREATED             STATUS             PORTS                      NAMES
2a90ef489a08   getting-started   "docker-entrypoint.s…"   About an hour ago   Up About an hour   127.0.0.1:3000->3000/tcp   cool_zhukovsk   
c26c6a7e4272   e11f9ca1e968   "docker-entrypoint.s…"   53 minutes ago   Up 53 minutes   127.0.0.1:3000->3000/tcp   happy_jackson
7a448c4aa1c5   e11f9ca1e968   "docker-entrypoint.s…"   2 hours ago      Up 2 hours      3000/tcp                   gallant_einstein


```


- **Question7:** "How long did it take to create the image after you updated the code? It is still shorter than the first time you did it, why?"

The first time about 12 sec and the second time it was about 2 seconds. 
  

- **Question8:** "What is the error message you get when you try to run the app container? Embed the error in your submission and explain why do you get this error at all?"
  
_It says the port is already allocated since anothe container is mapped to it and we should remove it _

```
docker run -dp 127.0.0.1:3000:3000 getting-started

81d9fd001b64f6c1cd735273412befaac676775591547b5702071846cc9f432f
docker: Error response from daemon: driver failed programming external connectivity on endpoint infallible_haslett (89af115c1dde8282744befb875461473e62b2619778584a069599dd783bb04b9): Bind for 127.0.0.1:3000 failed: port is already allocated.

```


- **Question9:** Repeating  all the step for app update for: `<p className="text-center">What tasks no to do for CSN400 yet! Add one above!</p>`
</details>

----


```
question 9 screenshot

```

<img src=" docker-images/q9-screenshot.png" style="float: left; margin-right: 10px;"/> 


  


-----


## Part B - Share the application

### Share the application 

  <img src=" docker-images/share application on the docker hub.png" style="float: left; margin-right: 10px;" />  


 ### screenshot showing the `url` with port number and the deployed app page.

<img src=" docker-images/Play-with -docker-Screenshot.png" style="float: left; margin-right: 10px;" />  

 ## Part C - Persist the DB
 
 ### docker volume inspect todo-db


```
[
    {
        "CreatedAt": "2023-06-16T00:23:18Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/todo-db/_data",
        "Name": "todo-db",
        "Options": null,
        "Scope": "local"
    }
]
```

## Part D - Multi container apps


output of `mysql> SHOW DATABASES;` and `dig mysql` and `mysql> SELECT * from todo_items;` 

```

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| todos              |
+--------------------+
5 rows in set (0.10 sec)
```
```
Status: Downloaded newer image for nicolaka/netshoot:latest
                    dP            dP                           dP   
                    88            88                           88
88d888b. .d8888b. d8888P .d8888b. 88d888b. .d8888b. .d8888b. d8888P
88'  `88 88ooood8   88   Y8ooooo. 88'  `88 88'  `88 88'  `88   88
88    88 88.  ...   88         88 88    88 88.  .88 88.  .88   88
dP    dP `88888P'   dP   `88888P' dP    dP `88888P' `88888P'   dP

Welcome to Netshoot! (github.com/nicolaka/netshoot)
Version: 0.11




 06fb26e30b0f  ~  dig mysql

; <<>> DiG 9.18.13 <<>> mysql
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 7996
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;mysql.                         IN      A

;; ANSWER SECTION:
mysql.                  600     IN      A       172.19.0.2

;; Query time: 10 msec
;; SERVER: 127.0.0.11#53(127.0.0.11) (UDP)
;; WHEN: Fri Jun 16 01:55:22 UTC 2023
;; MSG SIZE  rcvd: 44
```

mysql> select * from todo_items;

```

mysql> select * from todo_items;
+--------------------------------------+-------------------------+-----------+
| id                                   | name                    | completed |
+--------------------------------------+-------------------------+-----------+
| 4024a809-b674-40c1-a707-6e54720de4e8 | hello world too tired   |         0 |
| ff74c600-bcf5-48a1-8a9a-05503e6deef3 | this shall though pass  |         0 |
| 40928472-8a17-4e11-adf3-84f71e30a150 | world heritage          |         0 |
+--------------------------------------+-------------------------+-----------+
3 rows in set (0.01 sec)

mysql>

```
