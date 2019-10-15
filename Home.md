Micronaut开发指南
第一章 简介
首先上来吹一波B，框架怎么强大了，有超多XXX的特性了之类的，并且，框架的创作者也是名人之类的东东, 不过，牛逼照吹，细节介绍还是需要的：
1.	micronaut是一个基于jvm的现代全栈微服务框架，旨在构建模块化、易于测试的微服务应用程序。注意：重点是“全栈”、“微服务”
2.	micronaut是由grails框架的创建者开发的，它从多年来使用spring、spring boot和grails构建从monolits到microservices的实际应用中汲取了经验教训。这个经验教训，哥个人意见的确很有帮助，因为其实个人建议，springboot太蛋疼….（不要喷我）
3.	Micronaut旨在提供构建全功能微服务应用程序所需的所有工具，包括（工具是个好东西，其实哥最讨厌的就是一上来就是泰山压顶式的“框架”、“平台”、“架构”。哥最喜欢的就是提供“工具箱”式的东东，随时可以拆解，想用哪个，只需要从箱子里拿出相对应的Tool即可，而不是做任何事，都需要全套的东东）:
i)	依赖注入和控制反转（IOC）：Maut的IOC的确很有趣
ii)	合理的默认值和自动配置
iii)	配置和配置共享
iv)	服务发现
v)	HTTP路由
vi)	具有客户端负载平衡的http客户端
同时，micronaut旨在通过提供以下功能来避免spring、spring boot和grails等框架的缺点【重点来了】：
vii)	快速启动时间：这点对按需使用的Servless体系最有用
viii)	减少内存占用
ix)	最少使用反射
x)	最少使用代理
xi)	简单的单元测试
总结一下，以上其实说了那么多，用一句话概括就是：老子功能强大、吃的是草，产的是奶；你有的我都有，你没有的我也有！
从历史上看，spring和grails等框架并不是为在无服务器功能、android应用程序或低内存占用微服务等场景中运行而设计的。相比之下，micronaut被设计成适用于所有这些场景。



这个目标是通过使用Java的注释处理器来实现的【java中是annotationProcessor，kotlin是kapt】，这些处理器可以支持任何支持它们的JVM语言，包括netty上的HTTP服务器和客户端。为了向spring和grails提供类似的编程模型，这些注释处理器预编译了必要的元数据，以便执行di、定义aop代理并将应用程序配置为在microservices环境中运行。micronaut中的许多api都深受spring和grails的启发。通过这样的设计，开发人员就能非常容易上手。


第二章 安装创建MNAUT应用

使用 SDKMAN安装
Linux系统上使用SDKMAN安装最方便。按照如下命令：
$ sdk update
$ sdk install micronaut 1.3.0.BUILD-SNAPSHOT（版本可选）
安装完毕之后，你就可以使用mn cli了：
$ mn 
| Starting interactive mode... 
| Enter a command name to run. Use TAB for completion: 
mn>

windows上安装二进制
•	从Micronout网站下载最新二进制文件
•	将二进制文件提取到适当的位置（例如：C:\ micronaut）
•	创建一个指向安装目录的环境变量micronaut_home，即C:\ micronaut
•	更新PATH环境变量，追加%micronaut_home%\bin
从源码构造
$ git clone https://github.com/micronaut-projects/micronaut-core.git
Cd到micronaut-core目录，运行以下命令：
$ ./gradlew cli:fatJar
编辑文件：~/.bash_profile，添加环境变量：
export MICRONAUT_HOME=~/path/to/micronaut-core export PATH="$PATH:$MICRONAUT_HOME/cli/build/bin"
刷新文件：source ~/.bash_profile

创建一个服务端应用
虽然使用micronaut cli不是必须的，但micronaut cli是创建新服务器应用程序的最快方式。使用cli，您可以在groovy、java或kotlin（默认为java）中创建一个新的micronaut应用程序。下面的命令使用Java创建了一个新的“Hello World”服务器应用程序，并使用Gradle构建：
$ mn create-app hello-world –lang=可以指定语言（值为kotlin、java、groovy）
以上命令将在名为Hello World的目录中创建一个新的Java应用程序，其特征是构建一个层次结构。应用程序可以使用./gradlew run运行：
$ ./gradlew run > Task :run [main] INFO io.micronaut.runtime.Micronaut - Startup completed in 972ms. Server Running: http://localhost:28933
默认情况下，micronaut http服务器配置为在端口8080上运行。有关更多选项，请参阅 “在特定端口上运行服务器”一节。
下面就是要响应“hello world”的服务了，响应服务，当然小伙伴上来就是创建“路由Handler”了，当然，spring的习惯是“控制器”（其实哥更喜欢Handler这个说法）：
【关于代码，哥这里就全部使用kotlin了，因为java太烂（别喷哥，哥只是说java的语法语言要素太烂），groovy太随便what?不服kotlin，不服就回家洗洗睡吧】
import io.micronaut.http.MediaType 
import io.micronaut.http.annotation.Controller 
import io.micronaut.http.annotation.Get 
Controller("/hello") （1）
class HelloController { 
@Get(produces = [MediaType.TEXT_PLAIN]) （2）
fun index(): String = "Hello World" （3）
}
以上代码，相信小伙伴都看的懂，看不懂的，回家好好复习一下spring先！
使用curl请求（小伙伴都喜欢用postman，不过哥介绍一个工具：Httpie，可能更方便），就能得到如下结果：
$ curl http://localhost:8080/hello 
Hello World
可以看到，整个工程中有一个main函数：
import io.micronaut.runtime.Micronaut 
object Application { 
@JvmStatic 
fun main(args: Array<String>) = Micronaut.run(Application.javaClass) 
}

创建一个Http Client
如前所述，micronaut包括http服务器和http客户端。Mnaut框架提供了一个现成的低级http客户端，您可以使用它来独立测试在上一节中创建的hellocontroller
import io.micronaut.context.annotation.Property 
import io.micronaut.http.client.HttpClient 
import io.micronaut.http.client.annotation.Client 
import io.micronaut.runtime.server.EmbeddedServer 
import io.micronaut.test.annotation.MicronautTest 
import org.junit.jupiter.api.Assertions.assertEquals 
import org.junit.jupiter.api.Test 
import javax.inject.Inject 
@MicronautTest 
class HelloControllerSpec { 
@Inject lateinit var server: EmbeddedServer //自动在测试环境下注入共享字段
@Inject @field:Client("/") lateinit var client: HttpClient  //使用底层的HttpClient
@Test fun testHelloWorldResponse() { 
//使用阻塞模式，retrieve返回字符串响应
val rsp: String = client.toBlocking().retrieve("/hello") 
 assertEquals("Hello World", rsp) 
}
 }
你也可以使用一个特定的@Client注解，生成一个低级别的编译时的Http Client。
import io.micronaut.http.annotation.Get 
import io.micronaut.http.client.annotation.Client 
import io.reactivex.Single 
@Client("/hello") //client注解，使用相对路由
interface HelloClient { 
@Get //定义请求方式，注解中也可以定义相对路径
fun hello(): Single<String> //Rxjava返回值
}
使用@MicronautTest注解，可以直接从ApplicationContext中注入自定义Client：
import io.micronaut.context.annotation.Property 
import io.micronaut.test.annotation.MicronautTest 
import org.junit.jupiter.api.Assertions.assertEquals 
import org.junit.jupiter.api.Test 
import javax.inject.Inject 
@MicronautTest //定义test
class HelloClientSpec { 
@Inject lateinit var client: HelloClient //自动从ioc容器中注入client bean
@Test fun testHelloWorldResponse() {
assertEquals("Hello World", client.hello().blockingGet()) //使用Rxjava的blocking
}
 }
Client注解将自动在编译期生成实现，而不是使用运行时的代理。
运行以上测试！哥告诉你，结果是歇菜！这里坑就比较多了，还好哥填坑经验丰富，这里就记录一下填坑日记：
1．	Gradle依赖问题：
使用mn自动生成的project 脚手架，依赖有部分需要一定的修改，重点需要设置kapt注解处理器：
dependencies {
    kapt platform("io.micronaut:micronaut-bom:$micronautVersion")
    kapt "io.micronaut:micronaut-inject-java"
    kapt "io.micronaut:micronaut-validation"

    implementation platform("io.micronaut:micronaut-bom:$micronautVersion")
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8:${kotlinVersion}"
    implementation "org.jetbrains.kotlin:kotlin-reflect:${kotlinVersion}"
    implementation "io.micronaut:micronaut-runtime"
    implementation "io.micronaut:micronaut-http-server-netty"
    implementation "io.micronaut:micronaut-http-client"
    implementation "io.micronaut:micronaut-inject"
    runtimeOnly "com.fasterxml.jackson.module:jackson-module-kotlin:2.9.8"
    runtimeOnly "ch.qos.logback:logback-classic:1.2.3"


    kaptTest "io.micronaut:micronaut-inject-java"
    kaptTest "io.micronaut:micronaut-validation"
    kaptTest platform("io.micronaut:micronaut-bom:$micronautVersion")

    testImplementation platform("io.micronaut:micronaut-bom:$micronautVersion")
    testImplementation "io.micronaut:micronaut-inject"
    testImplementation "org.junit.jupiter:junit-jupiter-api"
    testImplementation "org.jetbrains.spek:spek-api:1.1.5"
    testImplementation "io.micronaut.test:micronaut-test-junit5:1.1.1"
    testImplementation "org.mockito:mockito-junit-jupiter:2.22.0"
    testImplementation "io.micronaut.test:micronaut-test-spock:1.1.1"
//    testImplementation "org.jetbrains.kotlin:kotlin-test:$kotlinVersion"

    testRuntimeOnly "org.junit.jupiter:junit-jupiter-engine"
    testRuntimeOnly "org.jetbrains.spek:spek-junit-platform-engine:1.1.5"
}

另外，根据你使用的测试框架，Junit、kotlin-test、spock等可能需要不同的依赖。

2．	IDE无法调试问题：
不同IDE，需要进行相关配置设定，例如：Idea：
 

3．	运行MicronautTest特别慢
gradle build过程中，可能会遇到执行MicroautTest特别耗时的问题。此时需要具体分析原因：
3.1	例如操作系统上hosts配置是否正确（localhost配置host name）
3.2	由于MicronautServer默认端口有可能会随机运行，此时测试自动注入Client有可能遇到HttpClient Timout异常问题，解决办法是显式配置Micronaut Server Port端口：
micronaut：
  server:
host:localhost
port:8989



第三章 IOC容器
只要谈到IOC，那小伙伴肯定是脑筋都不动就说Spring了（所以说，习惯害死人啊，想想python、nodejs哪有那么多什么鬼IOC呢，因为人家通过魔术函数、元编程等机制，压根就不需要什么IOC:<）。不过呢，micronaut的确从spring获得了相当多的灵感，但和Spring不同的是，Spring的IOC是依赖于运行时的反射和代理的，而MNAUT框架使用编译期的机制来实现依赖注入。MNAUT框架的IOC的设计目标包括：
•	将反射作为最后手段
•	避免代理
•	优化启动时间
•	减少内存占用
•	提供清晰易懂的错误处理
并且，micronaut的ioc部分可以完全独立于micronaut本身，你可以完全单独使用它来开发任何类型的应用。因此，你需要在gradle中加入如下依赖以及annotionProcessor：
plugins {
 id "net.ltgt.apt" version "0.18" //应用Annotation Processing插件
} 
... 
dependencies {
//MNAUT执行依赖注入的annotion Processor包
kapt "io.micronaut:micronaut-inject-java:1.3.0.BUILD-SNAPSHOT" 
implementation "io.micronaut:micronaut-inject:1.3.0.BUILD-SNAPSHOT" ... 
//如果在test环境中需要使用bean等依赖注入，也许引入
testKapt "io.micronaut:micronaut-inject-java:1.3.0.BUILD-SNAPSHOT" 
...
 }
IOC的使用入口，就是ApplicationContext，如下所示：
ApplicationContext.run().use { ctx ->
MyBean myBean = ctx.getBean(MyBean.class)
}
3.1 定义 Beans
MNAUT框架实现了JSR-333（javax.inject）java依赖注入规范。因此，所有javax.inject中的注解，你都可以直接使用：
interface Engine { 
val cylinders: Int 
fun start(): String 
} 
@Singleton class V8Engine : Engine { 
override var cylinders = 8 
override fun start(): String { return "Starting V8" } 
} 
@Singleton class Vehicle(private val engine: Engine) { 
fun start(): String { return engine.start() } 
}
要获取bean，只需要使用BeanContext即可：
val vehicle = BeanContext.run().getBean(Vehicle::class.java) 
println(vehicle.start())

MNAUT框架将自动发现类路径上的依赖注入元数据，并根据所定义的注入点将bean连接在一起。micronaut支持以下类型的依赖注入：
•	构造函数注入（必须是一个公共构造函数或用@inject注释的单个构造函数）
•	Field注入
•	JavaBean属性注入
•	方法参数注入
3.2 MNAUT如何工作?
MNAUT宣扬的一个亮点是：不使用反射进行依赖注入。那么，他是如何做到的呢？魔法就在与gradle依赖文件中添加的那些AST转换（Groovy）和注解处理器（Java）了，正式使用了这些annotionProcessor（kapt），MNAUT才能在编译期自动生成实现了BeanDefinition的类。
ASM字节码库用于生成类，因为MICRONOTT在AOT期间就知道注入点，所以不需要像运行Spring那样在运行时扫描所有的方法、字段、构造函数等。
此外，由于在bean的构造中不使用反射，所以JVM可以更好地内嵌和优化代码，从而获得更好的运行时性能和减少内存消耗。这种特性，尤其对于那些非singleton scope的，依赖于bean一次性创建性能的应用尤其重要（这也是为什么哥要重点翻译MNAUT开发指南的原因了！, 在当前无服务器开发模式满天飞的时代，无服务器就是对你的框架、运行时启动的性能要求远大于启动后运行的性能要求！）
另外，使用MNAUT的应用的启动时间和内存消耗不像使用运行时反射的框架，会取决于你的代码基（codebase）的大小。基于反射的ioc框架为代码中的每个字段、方法和构造函数加载和缓存反射数据。因此，随着代码的增长，内存需求也随之增加，而对于MNAUT来说，因为是在AOT期间处理了所有的依赖注入以及关系，运行时内存的消耗，完全和你的code大小毫无关系。
3.3 BeanContext
这个对象，相信小伙伴都很熟悉了，IOC容器都需要用到它（同时，它也实现了BeanDefinitionRegistry），他也同样是MNAUT框架的初始化点。一般来说，应用开发者不需要和BeanContext API打交道，只需要简单的使用定义在io.micronaut.context.annotation包下的javax.inject注解注入你的依赖即可。（当然，如果要深入扩展MNAUT，了解BeanContext的具体细节代码、实现机制还是很有必要的）
3.4	可注入的容器类型
MNAUT本地支持注入一下类型bean：
Type	Description	Example
java.util.Optional
如果bean不存在，则empty()将被注入	Optional<Engine>
java.lang.Iterable
可迭代的类型以及子类型，如List、Collection	Iterable<Engine>
java.util.stream.Stream
 lazy Stream类型的bean	Stream<Engine>
Array
本地数组	Engine[]
Provider
javax.inject.Provider类型	Provider<Engine>

3.5 Bean Qualifiers
想要通过名字来辨识bean，可以使用Named注解，如下面的代码：

interface Engine { 
val cylinders: Int 
fun start(): String 
} 
@Singleton class V6Engine : Engine { 
override var cylinders: Int = 6 
override fun start(): String { 
return "Starting V6" 
}
} 
@Singleton class V8Engine : Engine { 
override var cylinders: Int = 8 
override fun start(): String { 
return "Starting V8" 
} 
}
 @Singleton class Vehicle @Inject constructor(@param:Named("v8") private val engine: Engine) { 
fun start(): String { 
return engine.start() 
} 
}
你也可以在Bean的Class级别使用@Named注解来显式的定义bean名称
【不过，这里哥非常的奇怪并惊讶，竟然只需要使用“v8”这个名字，MNAUT就可以知道注入V8Engine这个bean而不是V6？难道是前缀优先匹配？如果还有个Bean，名字叫V8Enginee，MNAUT会注入哪个bean呢？】
Qualifying By Annotation
除了能够按名称进行限定之外，还可以使用Qualifier注解构建自己的注解。例如，请考虑以下注释：
import javax.inject.Qualifier 
import java.lang.annotation.Retention 
import java.lang.annotation.RetentionPolicy.RUNTIME 
@Qualifier 
@Retention(RUNTIME) 
annotation class V8
上面的注释本身使用@qualifier注释进行注释，以将其指定为限定符。然后可以在代码的任何注入点使用注释。例如：
@Inject constructor(@V8 val engine: Engine) {…}
【难道注解方式也是前缀匹配？】
Primary and Secondary Beans
Primary注解是一个限定符，它指示在多个可能的接口实现的情况下应该选择一个bean作为主bean：
interface ColorPicker { fun color(): String }
如果上面的接口被多个类实现：
import io.micronaut.context.annotation.Primary 
import javax.inject.Singleton 
@Primary 
@Singleton 
class Green: ColorPicker { override fun color(): String { return "green" } }
第二个实现：
import javax.inject.Singleton 
@Singleton 
class Blue: ColorPicker { override fun color(): String { return "blue" } }
此时，如果其他bean中要注入：
@Controller("/test") 
class TestController(val colorPicker: ColorPicker) { 
@Get fun index(): String { return colorPicker.color() } 
}
colorPicker是注入哪个呢？答案是注入Green！如果你一个接口有多个实现，且没有任何实现被@Primary注解注释，则MNAUT会抛出UniqueBeanException异常。
3.6 Scopes
MNAUT框架具有基于jsr-330的可扩展bean作用域机制。支持以下默认作用域
Type	
@Singleton
单例
@Context
ApplicationContext
@Prototype
元型
@Infrastructure
指定bean不能使用@Replaces替换

@ThreadLocal
线程本地bean
@Refreshable
允许通过 /refresh端点进行刷新
@RequestScope
每个HTTP请求都会创建一个

你还可以通过定义一个注解了@Singleton的且实现了 CustomScope接口的bean来定义额外的scope。
注意， micronaut默认启动ApplicationContext时，@singleton作用域的bean是按需创建的，因此MNAUT框架经过这样特殊的设计后，启动时间非常快。如果这给你的应用带来了问题，您可以选择使用@Context注释，它将对象的生命周期绑定到applicationcontext的生命周期。换句话说，当applicationContext启动时，将创建bean。或者，您可以用@Parallel注解任何@singleton范围的bean，这允许在不影响整个启动时间的情况下并行初始化bean。
3.6.2 Refreshable Scope
这个Scope要特别说明一下，顾名思义，他可以通过/refresh端点来刷新bean。那么，如何发布refresh event呢？看下面：
@Refreshable 
open class WeatherService { 
private var forecast: String? = null 
@PostConstruct 
fun init() { 
forecast = "Scattered Clouds " + SimpleDateFormat("dd/MMM/yy HH:mm:ss.SSS").format(Date()) 
}
 open fun latestForecast(): String? { return forecast }
 }
调用 /refresh端点或发布refreshEvent时，实例将失效，并在下次请求对象时创建新实例。例如：
applicationContext.publishEvent(RefreshEvent())
3.6.3 元注解中定义Scope
作用域可以在元注释上定义，然后可以应用于你自己的类。考虑下面的元注释示例：
import io.micronaut.context.annotation.Requires 
import javax.inject.Singleton 
@Requires(classes = [Car::class]) //此scope必须定义在Car 类上
@Singleton 
@MustBeDocumented 
@Retention(AnnotationRetention.RUNTIME) 
annotation class Driver
在上面的示例中，@singleton注释被应用到@driver注释，这将导致每个用@driver注释的类被视为singleton。注意，使用这种scope，是无法覆盖的。例如，以下内容不会覆盖@driver声明的作用域，并且无效：
@Driver 
@Prototype 
class Foo {}
如果你希望覆盖作用域，则应在@driver上使用@DefaultScope注释，该注释允许在没有其他作用域时指定默认作用域：
@Requires(classes = [Car::class]) 
@DefaultScope(Singleton::class) 
@Documented 
@Retention(RUNTIME) 
annotation class Driver
3.7 Bean Factories
某些情况下，可能希望将一个不属于您的代码库（如第三方库提供的代码库）的类作为bean提供。在这种情况下，不能对已编译的类进行注释。此时，你就只能使用Bean工厂实现一个@Factory了（这个相信小伙伴在spring都用的很6了）：
@Singleton internal class CrankShaft
 internal class V8Engine(private val crankShaft: CrankShaft) : Engine { 
private val cylinders = 8
 override fun start(): String { return "Starting V8" }
 } 
@Factory internal class EngineFactory { 
@Singleton fun v8Engine(crankShaft: CrankShaft): Engine {
 return V8Engine(crankShaft) 
} 
}
3.8 Conditional Beans
有时，您可能希望根据各种潜在因素（包括类路径、配置、其他bean的存在等）有条件地加载bean。@Requires注释提供了在bean上定义一个或多个条件的能力：
@Singleton 
@Requirements(Requires(beans = [DataSource::class]), Requires(property = "datasource.url")) class JdbcBookService(internal var dataSource: DataSource) : BookService {…}
上面的bean定义了两个条件。
第一个指示数据源bean必须存在才能加载该bean。
第二个要求确保在加载JdbcBookService  bean之前设置了datasource.url属性。
如果你在多个bean上有相同的多个@Requires需要定义，那么您可以使用自定义的注解来避免重复：
@Documented 
@Retention(AnnotationRetention.RUNTIME) 
@Target(AnnotationTarget.CLASS, AnnotationTarget.FILE) 
@Requirements(Requires(beans = [DataSource::class]), Requires(property = "datasource.url")) 
annotation class RequiresJdbc
下面来看看@Requirements的各种配置属性：
Requirement	Example
要求一个或多个classes存在（但不一定配置成bean）	@Requires(classes=javax.servlet.Servlet)
要求一个或多个classes不存在	@Requires(missing=javax.servlet.Servlet)
要求一个或多个bean被配置	@Requires(beans=javax.sql.DataSource)
要求一个或多个bean不被配置	@Requires(missingBeans=javax.sql.DataSource)
要求应用一个环境	@Requires(env="test")
要求未应用一个环境	@Requires(notEnv="test")
要求另一个配置包出现	@Requires(configuration="foo.bar")
要求另一个配置包不出现	@Requires(missingConfigurations="foo.bar")
要求制定SDK	@Requires(sdk=Sdk.JAVA, value="1.8")
要求给定注解的类必须在包扫描时有效	@Requires(entities=javax.persistence.Entity)
要求指定属性值存在	@Requires(property="data-source.url")
@Requires(property="foo", value="John", defaultValue="John")
@Requires(property="foo", notEquals="Sally")
要求指定属性值不存在	@Requires(missingProperty="data-source.url")
要求指定文件存在	@Requires(resources="file:/path/to/file")
要求给定类路径下存在指定资源	@Requires(resources="classpath:myFile.properties")

有条件的bean配置，虽然很强大，但带来一个调试问题：如果报错，你如何看出是是bean本身问题，还是因为没满足条件从而没加载你要的bean？通过在日志中开启如下选项，可以帮助你查找原因：（logback.xml）
<logger name="io.micronaut.context.condition" level="DEBUG"/>

3.9 Bean Replacement
这个功能，哥只能说很好，很强大了。相比于spring，bean有名字，只要创建一个同名的bean就可以有效地覆盖它，而不管bean的类型如何。spring还具有bean注册顺序的概念，因此在spring引导中，在控制bean如何相互覆盖之后，有@AutoConfigureBefore和@AutoConfigureAfter。Spring的这个功能，看起来很强大，但实际上用起来，可以说灰常的蛋疼：
1、	这功能非常难调试
2、	bean加载顺序更改，很容易导致意外结果
3、	具有相同名称的bean但是类型不同，却能够互相覆盖
为了解决spring中的这些问题，MNAUT框架做了一个约定：没有bean名称或加载顺序的概念！
不能用另一个完全不同类型的bean重写另一个bean！
但spring中的概念也不是一无是处了！有时候的确需要重写框架中的bean或者别人定义的bean，此时怎么办呢？MNAUT框架使用一个显式的注解：@Replaces来支持这个功能！使用显式定义的@Replaces注解，它很好地集成了对条件bean的支持，并清晰地记录和表达了开发人员的意图。任何现有的bean都可以被@Replaces注解的bean替换，如下所示：
@Singleton 
@Requirements(Requires(beans = [DataSource::class]), Requires(property = "datasource.url")) class JdbcBookService(internal var dataSource: DataSource) : BookService {…}
你可以在src/test/java目录下，定义一个仅用于测试的替换bean：
@Replaces(JdbcBookService::class) 
@Singleton 
class MockBookService : BookService { 
var bookMap: Map<String, Book> = LinkedHashMap() 
override fun findBook(title: String): Book? { return bookMap[title] } 
}
Factory Replacement
@Replaces注释还支持工厂参数。该参数允许替换工厂bean的全部或工厂创建的特定类型，例如：
@Factory 
class BookFactory { 
@Singleton internal fun novel(): Book { return Book("A Great Novel") } 
@Singleton internal fun textBook(): TextBook { return TextBook("Learning 101") } 
}
如果你想替换Book这个工厂bean创建的bean，可以这么做：
@Factory 
@Replaces(factory = BookFactory::class) 
class CustomBookFactory { 
@Singleton 
internal fun otherNovel(): Book { return Book("An OK Novel") } 
}
只需要在FactoryBean中重写你想要替换的创建bean的function即可。当然，你也可以直接把@Replaces定义在方法上：
@Factory 
class TextBookFactory { 
@Singleton 
@Replaces(value = TextBook::class, factory = BookFactory::class)
 internal fun textBook(): TextBook { return TextBook("Learning 305") } 
}
Default Implementation
我们都知道，对外接口的设计原则是：公开的api，接口的默认实现（所有实现都尽量不要公开）最好不要公开为公共api的一部分。
但这样一来，他们的默认实现就无法替换了！解决方案是用@DefaultImplementation注释接口，以指示如果用户创建了一个@Replaces（yourInterface.class）的bean，应该替换哪个实现。
import io.micronaut.context.annotation.DefaultImplementation 
@DefaultImplementation(DefaultResponseStrategy::class) 
interface ResponseStrategy
默认实现为：
import javax.inject.Singleton 
@Singleton 
internal class DefaultResponseStrategy : ResponseStrategy
你如果想替换，按照如下方式：
import io.micronaut.context.annotation.Replaces 
import javax.inject.Singleton 
@Singleton 
@Replaces(ResponseStrategy::class) 
class CustomResponseStrategy : ResponseStrategy
这样，就能替换内部的ResponseStrategy接口的默认实现DefaultResponseStrategy了。
3.10 Bean Configurations
如果你想在一个package中定义所有的bean，可以使用@Configuration元注释在包上进行注解。【对单一项目，哥推荐这么做。Bean的定义太分散，查找修改起来是件很蛋疼的事。但对于多项目（例如gradle/maven具有自项目的项目），就没法定义在一个包里了，此时，哥觉得最好的实践，就是每个项目，单独分出一个org…..beans…configurations包用于统一的bean定义】：
@Configuration 
@Requires(beans = javax.sql.DataSource)
package my.package 
import io.micronaut.context.annotation.Configuration
在上面的示例中，只有当javax.sql.datasource bean存在时，才会加载带注释包中的所有bean定义并使其可用。这允许您实现bean定义的条件自动配置。
注意:java和kotlin也可以通过package-info.java支持此功能。Kotlin不支持1.3版的package-info.kt。
3.11 Life-Cycle Methods
如果你希望bean在构造完成后，执行一个特定的方法，可以使用@ javax.annotation.PostConstruct注解：
import javax.annotation.PostConstruct 
import javax.inject.Singleton 
@Singleton 
class V8Engine：Engine {
var cylinders：Int = 8 
var initialized：Boolean = false 
fun start()：Start {
 if(!initialized) throw IllegalStateException("Engine not initialized!") 
return "Starting V8"
 } 
@PostConstruct 
fun initialize() { 
this.initialized = true
}
 }
如果你希望在上下文关闭前调用某个方法，可以使用@PreDestory注解：
import javax.annotation.PreDestroy 
import java.util.concurrent.atomic.AtomicBoolean 
import javax.inject.Singleton 
@Singleton 
class PreDestroyBean：AutoCloseable { 
var stopped：AtomicBoolean = AtomicBoolean(false) 
@PreDestroy 
@Override 
fun close() { 
stopped.compareAndSet(false, true)
 } 
}
对于FactoryBean，可以在工厂方法上使用@Bean注解指定bean中的destory方法：
import io.micronaut.context.annotation.Bean 
import io.micronaut.context.annotation.Factory 
import javax.inject.Singleton 
@Factory 
class ConnectionFactory { 
@Bean(preDestroy = "stop") 
@Singleton Connection connection() { 
Connection()
 } 
}
import java.util.concurrent.atomic.AtomicBoolean 
class Connection { 
val stopped：AtomicBoolean = new AtomicBoolean(false) 
void stop() { 
stopped.compareAndSet(false, true)
 }
 }

3.12 Context Events
micronaut通过上下文支持通用事件系统。ApplicationEventPublisher用于发布事件，ApplicationEventListener  API用于侦听事件。事件系统不限于Micronaut发布的事件，也可用于用户创建的自定义事件
Publishing Events
ApplicationEventPublisher支持任何类型的事件，但是micronaut发布的所有事件都扩展 ApplicationEvent接口【建议自定义事件也实现此接口】。若要发布事件，请直接从上下文或通过依赖项注入获取ApplicationEventPublisher的实例，并使用事件对象执行publish event方法：
data class SampleEvent(val message: String = "Something happened") 
import io.micronaut.context.event.ApplicationEventPublisher 
import javax.inject.Inject 
import javax.inject.Singleton 
@Singleton
 class SampleEventEmitterBean { 
@Inject
 internal var eventPublisher: ApplicationEventPublisher? = null 
fun publishSampleEvent() { 
eventPublisher!!.publishEvent(SampleEvent()) 
}
 }
特别注意：默认情况下，发布事件是同步的！publishevent方法在执行完所有侦听器之后才会返回。如果此工作需要大量时间，请将其移到线程池中！！、
Listening for Events
要实现监听事件，可以实现ApplicationEventListener接口：
import io.micronaut.context.event.ApplicationEventListener 
import io.micronaut.docs.context.events.SampleEvent 
@Singleton 
class SampleEventListener : ApplicationEventListener<SampleEvent> { 
var invocationCounter = 0 
override fun onApplicationEvent(event: SampleEvent) { 
invocationCounter++ 
}
 }
import io.kotlintest.shouldBe 
import io.kotlintest.specs.AnnotationSpec 
import io.micronaut.context.ApplicationContext 
import io.micronaut.docs.context.events.SampleEventEmitterBean 
class SampleEventListenerSpec : AnnotationSpec() { 
@Test 
fun testEventListenerWasNotified() { 
val context = ApplicationContext.run() 
val emitter = context.getBean(SampleEventEmitterBean::class.java) 
val listener = context.getBean(SampleEventListener::class.java) listener.invocationCounter.shouldBe(0) 
emitter.publishSampleEvent() 
listener.invocationCounter.shouldBe(1) 
}
 }
更加简便的，如果你不想实现ApplicationEventListener接口，你可以直接使用@EventListener元注解标注监听器方法：
import io.micronaut.docs.context.events.SampleEvent 
import io.micronaut.runtime.event.annotation.EventListener 
@Singleton 
class SampleEventListener { 
var invocationCounter = 0 
@EventListener
internal fun onSampleEvent(event: SampleEvent) {
 invocationCounter++
 }
 }
之前说过，上下文事件是同步执行的，如果Listener的执行非常耗时，会出现阻塞。此时，你可以使用@Async注解，让监听器在单独的线程中执行：
import io.micronaut.docs.context.events.SampleEvent 
import io.micronaut.runtime.event.annotation.EventListener 
import io.micronaut.scheduling.annotation.Async 
import java.util.concurrent.atomic.AtomicInteger 
@Singleton 
open class SampleEventListener { 
var invocationCounter = AtomicInteger(0) 
@EventListener 
@Async 
open fun onSampleEvent(event: SampleEvent) { 
println("Incrementing invocation counter...")
invocationCounter.getAndIncrement() 
}
 } 
import io.kotlintest.eventually 
import io.kotlintest.seconds 
import io.kotlintest.shouldBe 
import io.kotlintest.specs.AnnotationSpec 
import io.micronaut.context.ApplicationContext 
import io.micronaut.docs.context.events.SampleEventEmitterBean 
import org.opentest4j.AssertionFailedError 
class SampleEventListenerSpec : AnnotationSpec() {
 @Test 
// @Ignore // TODO can't get this to pass on CI, any help is welcome 
fun testEventListenerWasNotified() { 
val context = ApplicationContext.run() 
val emitter = context.getBean(SampleEventEmitterBean::class.java) 
val listener = context.getBean(SampleEventListener::class.java) listener.invocationCounter.get().shouldBe(0) 
emitter.publishSampleEvent() 
eventually(5.seconds, AssertionFailedError::class.java) {
println("Current value of counter: " + listener.invocationCounter.get()) listener.invocationCounter.get().shouldBe(1) 
}
}
}
默认情况下，事件侦听器将在容器的scheduled执行器上运行。您可以在application.yml中根据需要配置此线程池：
micronaut: 
  executors: 
    scheduled: 
      type: scheduled
      core-pool-size: 30
3.13 Bean Events
与Spring类似，你可以使用如下两个接口之一，拦截Bean的创建：
•	BeanInitializedEventListener-允许在设置属性之后但在@Postconstruct事件执行之前修改或替换bean。
•	BeanCreatedEventListener-允许在bean完全初始化并调用所有@Postconstruct之后修改或替换bean。
BeanInitializedEventListener接口通常与工厂bean结合使用。请考虑以下示例：
class V8Engine(var rodLength: Double) : Engine { 
override val cylinders = 8 
override fun start(): String { 
return "Starting V$cylinders [rodLength=$rodLength]" 
}
 } 
@Factory 
class EngineFactory { 
private var engine: V8Engine? = null 
private var rodLength = 5.7 
@PostConstruct 
fun initialize() { 
engine = V8Engine(rodLength) 
} 
@Singleton 
fun v8Engine(): Engine? { 
return engine 
} 
fun setRodLength(rodLength: Double) { 
this.rodLength = rodLength 
} 
}
@Singleton 
class EngineInitializer : BeanInitializedEventListener<EngineFactory> { 
override fun onInitialized(event: BeanInitializingEvent<EngineFactory>): EngineFactory {
val engineFactory = event.bean 
engineFactory.setRodLength(6.6) 
return event.bean as EngineFactory 
}
}
BeanCreatedEventListener 接口的作用，前面介绍过，他是在所有Bean完全初始化，且Postconstruct也执行完成后要调用的接口。这正是创建代理、修饰器的好时机！

3.14 Bean Introspection
从micronaut 1.1开始，已经支持jdk的Introspector内省Bean BeanIntrospector and BeanIntrospection接口允许查找Bean的内省，允许你实例化和读/写bean属性，而无需使用反射或缓存反射元数据，后者会为大bean消耗过多的内存。
Making a Bean Available for Introspection
与JDK的Introspector程序不同，MNAUT框架中的每个类都不能自动进行内省，要使类可用于内省，您必须至少在构建中启用micronaut的注释处理器，并确保运行时依赖micronaut核心：
kapt 'io.micronaut:micronaut-inject-java:1.3.0.BUILD-SNAPSHOT'
runtime 'io.micronaut:micronaut-core:1.3.0.BUILD-SNAPSHOT'
下面，开始使用@Introspected注解：
import io.micronaut.core.annotation.Introspected 
@Introspected 
data class Person(var name : String) { var age : Int = 18 }
一旦编译之后，你就可以使用BeanIntrospection API获取了：
//使用getIntrospection静态方法获取BeanIntrospection
val introspection = BeanIntrospection.getIntrospection(Person::class.java) 
//一旦获取了BeanIntrospection，就可以使用instantiate 方法初始化一个bean
val person : Person = introspection.instantiate("John") 
print("Hello ${person.name}") 
//从instrospection中获取一个BeanProperty
val property : BeanProperty<Person, String> = introspection.getRequiredProperty("name", String::class.java) 
//设置、获取属性值
property.set(person, "Fred") 
val name = property.get(person) 
print("Hello ${person.name}")

在Configuration类中使用@Introspected 注解
内省注解很强大。但有时候，需要内省的类在其他已经编译好的第三方库中，你无法控制。此时如何使用内省呢？要解决这个问题，你可以定义一个配置类，且在这个配置类上使用@Introspected注解中指定classes成员：
import io.micronaut.core.annotation.Introspected 
@Introspected(classes = [Person::class]) 
class PersonConfiguration
有了上面的配置类定义，PersonConfiguration 将为Persion生成内省
AnnotationMapper 
如果你希望内省一些已经存在的注解，然后希望将已有的注解转换为其他注解，则需要使用AnnotationMapper，可以参考EntityIntrospectedAnnotationMapper 例子。这里，我们暂时不介绍，等后面碰到了在继续。
The BeanWrapper API
BeanProperty 提供对给定类的读写属性值的原始访问，并且不提供任何自动类型转换。预期传递给set和get方法的值与基础属性类型匹配，否则将发生异常。为了提供额外的类型转换智能，BeanWrapper接口允许包装现有的bean实例，并从bean中设置和获取属性，并在必要时执行类型转换。
//使用静态的getWrapper方法获取指定bean的BeanWrapper
val wrapper = BeanWrapper.getWrapper(Person("Fred"))
//设置属性，并执行类型转换，否则抛出异常： ConversionErrorException
wrapper.setProperty("age", "20")
val newAge = wrapper.getRequiredProperty("age", Int::class.java)
println("Person's age now $newAge")
3.15 Bean 验证
micronaut 1.2以后，micronaut就内置了对用javax.validation注释进行注释的bean的验证支持：
compile 'io.micronaut:micronaut-validation'
注意，micronaut的实现目前并不完全符合bean验证器规范，因为规范严重依赖于基于反射的api。目前不支持以下功能：
•	对泛型参数类型的注释，因为只有Java语言支持此功能。
•	与约束元数据api的任何交互，因为micronaut使用已计算的编译时间元数据。
•	基于xml的配置
•	与使用javax.validation.constraintvalidator不同，您应该使用io.micronaut.validation.validator.constraints.ConstraintValidator定义自定义约束，该约束支持在编译期间注释验证。
如果你想要完整的Validation支持，你需要引入：compile 'io.micronaut.configuration:micronaut-hibernate-validator'
Validating Bean Methods
你可以在方法中验证任何参数：
@Singleton 
open class PersonService { 
open fun sayHello(@NotBlank name: String) { 
println("Hello $name")
 } 
}
如果运行sayHello 方法时，传递的name参数为空，则抛出：javax.validation.ConstraintViolationException异常
Validating Data Classes
验证类中的字段，你可以：
@Introspected 
data class Person( 
@field:NotBlank var name: String, 
@field:Min(18) var age: Int )
注意：要添加验证功能的bean，必须在bean上添加Introspected注解！
如果你想要手动验证，可以注入Validator：
@Inject lateinit var validator: Validator 
@Test fun testThatPersonIsValidWithValidator() { 
val person = Person("", 10) 
val constraintViolations = validator.validate(person) 
assertEquals(2, constraintViolations.size) 
}
当然，关于Validator还有很多内容。但是，根据哥的经验，validator不要使用太多。因为很多时候，项目的需求都是经常变化的，限定的太死，改动也比较大。仅仅保持简单的使用粒度会更加合适。至于Validator的其他内容，可以自行查阅官网文档把。
3.16 Bean Annotation Metadata
有时候，在项目中，你需要使用AnnotatedElement等各种API获取注解。但传统java项目，获取注解会大量使用反射，造成性能的损失。而MNAUT的BeanContext使用BeanDefinetion接口的AnnotationMetadata解决了这个问题：
BeanContext beanContext = ... // obtain the bean context Collection<BeanDefinition> 
definitions = beanContext.getBeanDefinitions(Qualifiers.byStereotype(Controller.class)) for(BeanDefinition definition : definitions) { 
AnnotationValue<Controller> controllerAnn = definition.getAnnotation(Controller.class); // do something with the annotation
 }
Aliasing / Mapping Annotations
有时候，一个注解的一个成员，和另一个成员是一样的。此时只需要使用别名注解定义即可：
public @interface Client { 
/** * @return The URL or service ID of the remote service */ 
@AliasFor(member = "id") 
String value() default ""; 
/** * @return The ID of the client */ 
@AliasFor(member = "value") 
String id() default ""; 
}
如果注解是你没法控制的，你就只能按照如下方式自己实现映射关系了：
•	实现AnnotationMapper接口
•	Define a META-INF/services/io.micronaut.inject.annotation.AnnotationMapper中指定实现类
•	添加实现类JAR到annotationProcessor（kapt）类路径
public class EntityIntrospectedAnnotationMapper implements NamedAnnotationMapper { 
@Nonnull 
@Override public String getName() {
 return "javax.persistence.Entity"; 
} 
@Override 
public List<AnnotationValue<?>> map(AnnotationValue<Annotation> annotation, VisitorContext visitorContext) { 
final AnnotationValueBuilder<Introspected> builder = AnnotationValue.builder(Introspected.class).member("excludedAnnotations", "javax.persistence.Transient"); 
return Collections.singletonList( builder.build() ); 
}
}

第四章 应用配置


