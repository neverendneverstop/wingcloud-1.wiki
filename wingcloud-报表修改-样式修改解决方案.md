## 基于localStorage实现信息共享(window.localStorage)

### 实现流程
1. 后台页面获取报表类型数据和样式数据
2. 提交修改信息，触发函数进行数据处理
3. 处理过的数据存储到localStorage中
4. 数据大屏监听后台页面对数据大屏的修改事件(window.addEventListener("storage", function ()),获取存储在localStorage中的数据
5. 清空localStorage(localStorage清空后才能保证同一张报表修改事件被监听到)
6. 数据在处理和筛选后传输至相应的待修改项 
7. 调用函数修改报表


### 流程图
![流程图](https://wingcloud-1257431311.cos.ap-chengdu.myqcloud.com/reportplay.jpg)

`by:neverendneverstop<591967094@qq.com>`

