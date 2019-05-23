这个项目是基于SpringBoot，有一个很大的优点就是基于注解而非配置文件，除了Spring以及MyBatis-Plus的包提供的一些注解之外，这里讲一下怎样使用自定义注解来优雅地完成功能。

# 注解的基础知识
关于注解的基础知识，可以参照我的这一篇博客：[java注解浅析](https://ztxpp.cc/2019/05/19/annotation/)

# 自定义注解的应用  
eg1：使用自定义注解+拦截器， 实现登录状态的检查。  

定义@Login注解：
```java
/**
 * 登录效验
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Login {
}
```

结合Interceptor设置登录状态判断：
AuthorizationInterceptor.java
```java
/**
 * 权限(Token)验证
 */
@Component
public class AuthorizationInterceptor extends HandlerInterceptorAdapter {
    @Autowired
    private TokenService tokenService;

    public static final String USER_KEY = "userId";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        //TODO: 判断该方法是否需要进行登录状态的校验。
        Login annotation;
        if(handler instanceof HandlerMethod) {
            annotation = ((HandlerMethod) handler).getMethodAnnotation(Login.class);
        }else{
            return true; //不需要登录状态校验，直接返回。
        }

        if(annotation == null){
            return true; //不需要登录状态校验，直接返回。
        }

        //下面的登录校验的业务逻辑不需要关注。
        //从header中获取token
        String token = request.getHeader("token");
        //如果header中不存在token，则从参数中获取token
        if(StringUtils.isBlank(token)){
            token = request.getParameter("token");
        }

        //token为空
        if(StringUtils.isBlank(token)){
            RRException exception = new RRException("token不能为空");
            exception.setCode(401);
            throw exception;
        }

        //查询token信息
        TokenEntity tokenEntity = tokenService.queryByToken(token);
        if(tokenEntity == null || tokenEntity.getExpireTime().getTime() < System.currentTimeMillis()){
            RRException exception = new RRException("token失效，请重新刷新token");
            exception.setCode(401);
            throw exception;
        }

        //设置userId到request里，后续根据userId，获取用户信息
        request.setAttribute(USER_KEY, tokenEntity.getUserId());

        return true;
    }
}
```

具体使用：
EvaluationRealtimeController.java
```java
/**
 * @author ztp
 * @date 2018-5-29
 * 列出一段时间内的，某个用户的评估结果，list形式
 */
@Login //这句话表示下面的方法，需要进过登录状态判断，必须是登录后才可以访问到的方法
@PostMapping("/list/duringTime/{startTime}/{endTime}")
@ApiOperation("列出一段时间内的，某个用户的评估结果")
public R listDuringTime(@ApiParam(value = "YYYY-MM-DD HH:mm:SS", required = true)@PathVariable("startTime") String startTime,
                         @ApiParam(value = "YYYY-MM-DD HH:mm:SS", required = true)@PathVariable("endTime") String endTime,
                         @ApiIgnore @RequestAttribute("userId") Long userId){
    List<TrainRealtimeInstanceEntity> list =evaluationRealtimeService.queryDuringTimeAndUserId(userId,startTime,endTime);
    return R.ok().put("list", list);
}
```