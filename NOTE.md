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
