# 自定义异常模块的使用
## RRException
这是自定义的异常类，目的是用比较优雅的方式处理程序中可能遇到的异常，例如：登录中出现账号密码错误，则能统一的抛出这个异常。
## RRExceptionHandler
这个是handle异常的处理器，对于全局性的异常，根据异常的类型来处理，例如：统一返回一个R（包含了code和msg）。

## 使用案例：
RRException
```java
public class RRException extends RuntimeException {
	private static final long serialVersionUID = 1L;
	
    private String msg;
    private int code = 500;
    
    public RRException(String msg) {
		super(msg);
		this.msg = msg;
	}
	
	public RRException(String msg, Throwable e) {
		super(msg, e);
		this.msg = msg;
	}
	
	public RRException(String msg, int code) {
		super(msg);
		this.msg = msg;
		this.code = code;
	}
	
	public RRException(String msg, int code, Throwable e) {
		super(msg, e);
		this.msg = msg;
		this.code = code;
	}

	public String getMsg() {
		return msg;
	}

	public void setMsg(String msg) {
		this.msg = msg;
	}

	public int getCode() {
		return code;
	}

	public void setCode(int code) {
		this.code = code;
	}
}
```

这是RRExceptionHandler，用来处理RRException。
```java
@RestControllerAdvice
public class RRExceptionHandler {
	private Logger logger = LoggerFactory.getLogger(getClass());

	/**
	 * 处理自定义异常
	 */
	@ExceptionHandler(RRException.class)
	public R handleRRException(RRException e){
		R r = new R();
		r.put("code", e.getCode());
		r.put("msg", e.getMessage());
//		logger.debug(e.getMsg(),e);
		return r;
	}

	@ExceptionHandler(DuplicateKeyException.class)
	public R handleDuplicateKeyException(DuplicateKeyException e){
		logger.error(e.getMessage(), e);
		return R.error("数据库中已存在该记录");
	}

	@ExceptionHandler(Exception.class)
	public R handleException(Exception e){
		logger.error(e.getMessage(), e);
		return R.error();
	}
}
```

这是一个Controller里面的业务逻辑示例。
```java
    @GetMapping("notToken")
    @ApiOperation("忽略Token验证测试")
    public R notToken(){
        try{
            test();
        }catch(RRException e){
            throw new RRException(e.getMsg());
        }
        return R.ok().put("msg", "返回一段信息");
    }

    private int test() throws RRException{
        throw new RRException("异常测试");
    }
```