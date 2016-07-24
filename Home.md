1: 创建基本结构
创建一个项目叫做myapp在一个空白文件夹中。这个目录将会是项目的根目录。

$ mkdir myapp
$ cd myapp/
创建一个没有任何依赖关系的package.json，可以通过npm init。

{ 
"name": "myapp", 
"version": "0.0.1", 
"description": "My app", 
"dependencies": { }, 
"devDependencies": { }, 
"author": "You"
}
