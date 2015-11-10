1. **[2015-11-10-notes]**

        1.Collections.shuffle(list); list打乱输出
        2.Convert.asInt(); 类型转换
        3.数据库事务的隔离级别:
        消息中心推送前会查询推送规则并且每次推送完之后要更新规则会出现死锁,先ConcurrentHashMap存放采用线程池延迟多少时间update                                
        (一个事务开始读取了某行数据，但是另外一个事务已经更新了此数据但没有能够及时提交,会出现回滚。已经提交则会出现脏数据!)
        线程池+多种处理方式  
        pushHandler线程池类+内部类处理存储消息,消费消息(不同的处理逻辑new 多个Handler) Handler构造器里构建不同处理逻辑的共同接口实现类 然后Handler消息信息的时候处理对应的逻辑
        4.git branch --set-upstream-to=origin/ac2.1  本地分支与远程关联