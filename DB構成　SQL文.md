

docker compose exec db mysql -u root -p

-- 1. データベース一覧を見る
SHOW DATABASES;

-- 2. 目的のデータベース（例: meal_reputation）を選ぶ
USE データベース名;

-- 3. テーブル一覧を見る
SHOW TABLES;

-- 4. テーブルの構成（カラム名など）を詳しく見る
DESCRIBE テーブル名;

USE MealReputation;