스프링 @MVC

@ReqeustMapping 핸들러 매핑

@RequestMapping(value="/user/add")
@RequestMapping(value="/user/add",method=RequestMethod.GET)
@RequestMapping(value="/user/edit", params="types=admin")
@RequestMapping(value="/view", headers="content-type=text/*")

```
@RequestMapping("/user") public class UserController (
    @RequestMapping("/add") public String add(. . . ) { }
}
```

