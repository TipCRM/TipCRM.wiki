### 查看所有部门：
 `GET public/api/departments`
 * RESPONSE JSON:
```
 [
   {
    id: 1,
    name: "部门一"
    total: 23
    manager: {
       id: 2
       name: "张三"
    }
    entry_user:
    entry_time:
}
]
```
`POST public/api/department`
  * REQUEST JSON
`
 {name: "部门一",managerId:1}
` 
`PUT public/api/department`
  * REQUST JSON
 {id: 1,
name: "部门一",
managerId:1}

`DELETE public/api/department/{departmentId}`
