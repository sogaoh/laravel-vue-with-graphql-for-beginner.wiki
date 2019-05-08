書籍 20 ページ

- JWT認証設定が壊れてしまっているケースがあった
    - 処置方法
        - `php artisan jwt:secret` -> JWT_SECRET が設定される（上書きのとき、警告が出る）
        - `php artisan config:cache`
