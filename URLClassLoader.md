URLClassLoader是ClassLoader的子类，它用于从指定URL加载类和资源。也就是说，通过URLClassLoader就可以加载指定jar中的class到内存中。

下面来看一个例子，在该例子中，我们利用URLClassLoader加载jar并运行其中的类的某个方法。

HelloService.java
```
package com.mindflow.demo;

public interface HelloService {

    String hello(String msg);
}
```

HelloService 接口实现类：
```
package com.mindflow.demo;

public class HelloServiceImpl implements HelloService {

    @Override
    public String hello(String msg) {
        String result = String.format("hello, %s", msg);
        System.out.println(result);
        return result;
    }
}
```

将上述两个类打包到demo.jar 并复制到/data 目录下，然后我们新建一个项目 使用URLClassLoader来加载demo.jar，如下：
```
import java.io.File;
import java.net.MalformedURLException;
import java.net.URL;
import java.net.URLClassLoader;

/**
 * ${DESCRIPTION}
 *
 * @author Ricky Fung
 */
public class App {

    public static void main(String[] args) throws MalformedURLException, ClassNotFoundException, IllegalAccessException, InstantiationException {
        File file = new File("/data/demo.jar");
        URL url = file.toURI().normalize().toURL();
        //自定义类加载器
        URLClassLoader loader = new URLClassLoader(new URL[] { url }, Thread.currentThread().getContextClassLoader());
        //load class
        Class cls = loader.loadClass("com.mindflow.demo.HelloServiceImpl");
        //构造类实例
        HelloService helloService = (HelloService) cls.newInstance();
        helloService.hello("ricky");
    }
}
```

