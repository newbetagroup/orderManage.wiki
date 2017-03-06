## 入门

Laravel通过Artisan提供了强大的控制台命令来处理非浏览器业务逻辑。要查看Laravel中所有的Artisan命令，可以通过在项目根目录运行：
```
php artisan list
```

对应输出如下（部分截图）：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_211849.jpg?_=5706624)  

其中一些命名我们已经比较熟悉了，比如创建迁移`make:migration`以及执行迁移`migrate`，又比如创建模型`make:model`，创建控制器`make:controller`等。

如果要查看具体某个命令的使用方法，比如我们要查看创建Artisan命令make:console的具体用法，可以使用如下命令：
```
php artisan help make:console
```

对应输出如下：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_212233.jpg?_=5706624)  

## 创建命令

Artisan 除了提供丰富的控制台命令之外，还允许我们通过`make:console`命令创建自己的控制台命令。上面我们已经使用`help`指令查看了`make:console`的用法，下面我们就沿着这条路走下去，一探究竟：创建命令并运行起来得到我们想要的各种结果。

首先我们创建一个最简单的命令，打印`Hello LaravelAcademy`，使用`Artisan`命令如下：
```
php artisan make:console HelloLaravelAcademy --command=laravel:academy
```
其中`HelloLaravelAcademy`是命令名，`laravel:academy`是控制台执行的命令，类似`make:console`。

执行完成后，会在`app/Console/Commands`目录下生成一个`HelloLaravelAcademy.php`文件：
```
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;

class HelloLaravelAcademy extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'laravel:academy';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Command description.';

    /**
     * Create a new command instance.
     *
     * @return void
     */
    public function __construct()
    {
        parent::__construct();
    }

    /**
     * Execute the console command.
     *
     * @return mixed
     */
    public function handle()
    {
        //
    }
}
```

其中`$signature`即为在控制台执行的命令名，`$description`为命令描述，`handle`方法为执行命令时调用的方法。

接下来我们简单编写`handle`方法如下：
```
public function handle()
{
    echo "Hello LaravelAcademy\n";
}
```
好了，一个最简单的命令已经编写好了，接下来要怎么执行并在控制台打印出“`Hello LaravelAcademy`”呢？

## 运行命令

在运行命令前需要将其注册到`App\Console\Kernel`的`$commands`属性中：
```
protected $commands = [
     ...  //其他命令类
     \App\Console\Commands\HelloLaravelAcademy::class
];
```
接下来我们就可以在控制台运行如下Artisan命令：
```
php artisan laravel:academy
```
终端就会打印出：
```
Hello LaravelAcademy
```

## 更多样的输入输出

当然，上面是最简单的情形，没有输入，写死的输出。实际环境中有更复杂的需求，有更多样的输入输出，下面我们来一一讨论。

### 定义输入

上面已经提到，我们可以通过修改`$signature`属性定义输入参数及选项，比如这里我们将上述`Hello`后面的字符串调整为通过输入参数来控制，可修改`$signature`如下：
```
protected $signature = 'laravel:academy {name}';
```
这样定义意味着name是必选参数，当然还支持更多自定义参数输入：
```
{name?} //可选参数
{name=LaravelAcademy} //默认name值为LaravelAcademy
```
为增强程序健壮性，我们将`name`修改为有默认值：
```
protected $signature = 'laravel:academy {name=LaravelAcademy}';
```

有时候我们还会在执行命令时传入一些选项，比如是否显示标点符号（虽然听上去很鸡肋，这里权当测试之用）， 那么我们可以修改`$signature`属性如下：
```
protected $signature = 'laravel:academy {name=LaravelAcademy} {--mark}';
```
如果调用命令时传递`--mark`则代表其值为`true`，否则为`false`，如果选项值在输入时通过用户设置，可定义`$signature`如下：
```
protected $signature = 'laravel:academy {name=LaravelAcademy} {--mark=}';
```

这样用户就可以在传入选项时通过=来为选项赋值，当然和参数一样，我们也可以为选项指定默认值：
```
protected $signature = 'laravel:academy {name=LaravelAcademy} {--mark=!}';
```

### 获取输入

定义好输入参数和选项后，又该如何获取其对应值呢？Laravel为我们提供了相应的方法。

获取参数值可以通过`Illuminate\Console\Command`的`argument`方法：
```
$name = $this->argument('name');
```
如果无参调用`argument`方法，则返回的是所有参数值数组。

获取选项值可以通过`Illuminate\Console\Command`的`option`方法：
```
$mark = $this->option('mark');
```
同理，无参调用`option`方法会返回所有选项值数组。

这样我们可以修改`HelloLaravelAcademy`的`handle`方法如下：
```
public function handle()
{
    $name = $this->argument('name');
    $mark = $this->option('mark');

    $string = 'Hello '.$name;
    if($mark)
        $string .= $mark;

    echo $string."\n";
}
```
这样我们在控制台输入如下Artisan命令：
```
php artisan laravel:academy
```
对应输出为：
```
Hello LaravelAcademy!
```
再运行如下Artisan命令：
```
php artisan laravel:academy Laravel --mark=?
```
对应输出为：
```
Hello Laravel?
```

### 我们甚至还可以完全让用户通过在控制台输入name来获取输入参数，首先修改handle方法如下：
```
public function handle()
{
    $name = $this->ask('What do you want to say Hello?');
    echo "Hello ".$name."\n";
}
```
然后在终端输入`php artisan laravel:academy`，交互页面如下：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_224643.jpg?_=5706624)  

如果是输入密码一类的敏感信息可以用`secret`替代`ask`方法。

有时候我们会根据用户的意愿选择继续还是中止：
```
public function handle()
{
    if($this->confirm('Do you want to continue?[y|n]')){
        $this->info("Continue");
    }else{
        $this->error("Interrupt");
    }
}
```
对应输出为：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_232437.jpg?_=5706624)

除了让用户手动输入外，还可以使用`anticipate`方法实现自动完成功能：
```
public function handle()
{
    $name = $this->anticipate('What is your name?', ['Laravel', 'Academy']);
    $this->info($name);
}
```
当然还可以使用`choice`方法为用户提供选择避免手动输入，用户只需选择对应索引即可：
```
public function handle()
{
    $name = $this->choice('What is your name?', ['Laravel', 'Academy']);
    $this->info($name);
}
```
对应交互页面如下：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_233106.jpg?_=5706624)

### 编写输出

关于输出字符串，上面我们简单使用了echo语句，其实Laravel提供了更为强大和多样化的方法：
```
public function handle()
{
    $this->info("Successful!");
    $this->error("Something Error!");
    $this->question("What do you want to do?");
    $this->comment("Just Comment it!");
}
```
执行`php artisan laravel:academy`对应输出如下：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_225422.jpg?_=5706624)  

### 表格

Artisan甚至可以输出表格：
```
public function handle()
{
    $headers = ['Name', 'Email'];
    $users = \App\User::all(['name', 'email'])->toArray();
    $this->table($headers, $users);
}
```
执行`php artisan laravel:academy`对应输出为：  
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_225643.jpg?_=5706624)  

### 进度条

当然对于复杂耗时的命令，进度条是必不可少的，
```
public function handle()
{
    $this->output->progressStart(10);

    for ($i = 0; $i < 10; $i++) {
        sleep(1);
        $this->output->progressAdvance();
    }

    $this->output->progressFinish();
}
```
执行`php artisan laravel:academy`对应输出为：
![](http://laravelacademy.org/wp-content/uploads/2015/10/2015-10-19_230505.jpg?_=5706624)  

## 从CLI之外调用Artisan

除了在控制台执行Artisan命令之外，还可以通过代码在别处调用Artisan命令，比如其它Artisan命令、控制器、路由或其他。
路由

在路由闭包中我们可以通过Artisan门面的`call`方法来调用本节创建的命令：
```
//在路由中调用Artisan命令
Route::get('testArtisan',function(){
    $exitCode = Artisan::call('laravel:academy', [
        'name' => 'Laravel学院', '--mark' => '！'
    ]);
});
```

### 其它Artisan命令
```
在一个Artisan命令中也可以调用另一个Artisan命令，还是通过call方法：

public function handle()
{
    $this->call('inspire');
}

如果想要调用一个Artisan命令并阻止其所有输出，可以使用callSilent方法：

public function handle()
{
    $this->callSilent('inspire');
}
```
        号外：除此之外，关于Artisan命令你还应该知道的是我们可以在创建的命令类的控制器或方法中注入任何依赖。这就意味着我们可以在命令类中使用注册到服务容器的所有类。
