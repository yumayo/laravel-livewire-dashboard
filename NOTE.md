Laravelのチュートリアルを行っていきます。

インストール - Laravel 12.x - Web 職人のための PHP フレームワーク
https://laravel.com/docs/12.x

```sh
composer global require laravel/installer
```

Failed to download doctrine/inflector from dist: The zip extension and unzip/7z commands are both missing, skipping.
The php.ini used by your command-line PHP is: /usr/local/etc/php/conf.d/docker-php-ext-sodium.ini
    Now trying to download from source

上記のエラーが発生しました。

zipをインストールして解決。

```sh
laravel new example-app
```

```log
composer: command not found
```

なぜかパスが通ってないので追加。

```sh
PATH=~/.composer/vendor/laravel/installer/bin:$PATH
```

```sh
cd example-app
npm install && npm run build
composer run dev
```

npm使うのか。
nvmでnode.jsをインストールしました。

```sh
composer run dev
```

```log
> Composer\Config::disableProcessTimeout
> npx concurrently -c "#93c5fd,#c4b5fd,#fb7185,#fdba74" "php artisan serve" "php artisan queue:listen --tries=1" "php artisan pail --timeout=0" "npm run dev" --names=server,queue,logs,vite --kill-others
[vite] 
[vite] > dev
[vite] > vite
[vite] 
[server] 
[server]    WARN  Unable to respect the `PHP_CLI_SERVER_WORKERS` environment variable without the `--no-reload` flag. Only creating a single server.  
[server] 
[queue] 
[queue]    INFO  Processing jobs from the [default] queue.  
[queue] 
[logs] 
[logs]    RuntimeException 
[logs] 
[logs]   The [pcntl] extension is required to run Pail.
[logs] 
[logs]   at vendor/laravel/pail/src/Guards/EnsurePcntlIsAvailable.php:15
[logs]      11▕      */
[logs]      12▕     public static function check(): void
[logs]      13▕     {
[logs]      14▕         if (! function_exists('pcntl_fork')) {
[logs]   ➜  15▕             throw new RuntimeException('The [pcntl] extension is required to run Pail.');
[logs]      16▕         }
[logs]      17▕     }
[logs]      18▕ }
[logs]      19▕
[logs] 
[logs]       +14 vendor frames 
[logs] 
[logs]   15  artisan:16
[logs]       Illuminate\Foundation\Application::handleCommand(Object(Symfony\Component\Console\Input\ArgvInput))
[logs] 
[logs] php artisan pail --timeout=0 exited with code 1
```

PHP_CLI_SERVER_WORKERSに--no-reloadを設定するといいらしいです。

pcntlも入れないと動かないようです。

あと、127.0.0.1でしか受け付けていないので、0.0.0.0を受け付けるようにします。

# ここからlivewire

クイックスタート | Laravel Livewire
https://livewire.laravel.com/docs/3.x/quickstart

```sh
composer require livewire/livewire
```

ファイルを2つ追加するらしい

```sh
php artisan make:livewire counter
```

チュートリアルに従ってファイルに書いていく

app/Livewire/Counter.php
resources/views/livewire/counter.blade.php
routes/web.php

```sh
php artisan livewire:layout
```

```log
View already exists: resources/views/components/layouts/app.blade.php
```

すでにあるらしい

resources/views/components/layouts/app.blade.php

テンプレートが必要みたいなので追加しました。
