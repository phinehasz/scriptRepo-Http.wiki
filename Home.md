```
tomm:
1. package org.sonar.java.checks.serialization;
SerialVersionUidCheck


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

```