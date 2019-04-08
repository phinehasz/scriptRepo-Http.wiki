```
tomm:
1.每次扫描存rule_id
  每个扫描类型发送前拿到rule

2.扫描配置接口修改
  配置项改成仅配置项的, 去掉List<ScanConfigItem>
  配置项的接口修改成单个子项的更新接口, 还是判断有无scanId

3.facade serial规则, 要先判断facade路径, 再是拿入参和返回值, 判断是否为本工程, 判断是否有继承/实现父类, 查看父类是否是本工程, 循环... 如果父有serial,子无UID那也不行

4.(int)规则
public class Foo{
    long a = 1000L;
    public void foo(){
       long b = 1000L;
       int i = (int)a;
       int i = (int)b;
       int i = (int)getLong();
       List<String> a = new ArrayList<>();
	a.sort(new Comparator<String>() {
		@Override
		public int compare(String o1, String o2) {
		    return (int)(Long.decode(o1)-Long.decode(o2));
		}
	});
    }

    public long getLong(){
       return a;
    }
    
}

5.sonar 和 custom的方式拿不到scanConfigItem时,用DEFAULT的repoType,设置default的方式去解决配置为空的情况.
```