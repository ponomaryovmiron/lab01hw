# Homework 
# ВЫВОДЫ В HOMEWORK'е!
## Клонирование tutorial-репозитория

```bash
cd "/home/vboxuser/Рабочий стол/project/projects/ponomaryovmiron_labs"
```

Переход в папку с лабораторными работами аккаунта `ponomaryovmiron`.

```bash
rm -rf lab01hw
```

Клонирование выполненного tutorial в новую папку `lab01hw`.

```bash
cd lab01hw
```

Переход в папку homework.

```bash
git remote remove origin
```

Удаление старой ссылки на репозиторий `lab01tut`.

```bash
git remote add origin https://github.com/ponomaryovmiron/lab01hw.git
```

Добавление нового удалённого репозитория `lab01hw`.

```bash
git branch -M main
```

Переименование основной ветки в `main`.

```bash
git config --global user.name "ponomaryovmiron"
```

Настройка имени пользователя Git.

```bash
git config --global user.email "godgezuru@gmail.com"
```

Настройка почты пользователя Git.

## Создание папки для результатов

```bash
mkdir -p homework
```

Создание папки, куда сохраняются результаты выполнения домашнего задания.

## Скачивание Boost

```bash
cd ~
```

Переход в домашний каталог пользователя.

```bash
rm -rf boost_1_69_0 boost-libs boost_1_69_0.tar.gz
```

Удаление старых файлов Boost, если они уже были.

```bash
wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
```

Скачивание архива Boost версии `1.69.0`.

```bash
tar -xzf boost_1_69_0.tar.gz
```

Распаковка архива Boost.

## Подсчёт файлов

```bash
find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l
```

Подсчёт количества файлов в директории `~/boost_1_69_0` без вложенных папок.

```bash
find ~/boost_1_69_0 -type f | wc -l
```

Подсчёт количества всех файлов в директории `~/boost_1_69_0` с учётом вложенных папок.

```bash
find ~/boost_1_69_0 -type f -name "*.hpp" | wc -l
```

Подсчёт количества заголовочных файлов `.hpp`.

```bash
find ~/boost_1_69_0 -type f -name "*.cpp" | wc -l
```

Подсчёт количества файлов с расширением `.cpp`.

```bash
find ~/boost_1_69_0 -type f ! -name "*.hpp" ! -name "*.cpp" | wc -l
```

Подсчёт остальных файлов, которые не являются `.hpp` и `.cpp`.

## Поиск файлов

```bash
find ~/boost_1_69_0 -type f -name "any.hpp"
```

Поиск полного пути до файла `any.hpp`.

```bash
grep -RIl "boost::asio" ~/boost_1_69_0
```

Поиск всех файлов, где встречается последовательность `boost::asio`.

## Сохранение результатов поиска

```bash
cd "/home/vboxuser/Рабочий стол/project/projects/ponomaryovmiron_labs/lab01hw"
```

Переход в папку репозитория homework.

```bash
cat > homework/results.txt <<EOF
Count of files in ~/boost_1_69_0 without nested directories:
$(find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l)

Count of all files in ~/boost_1_69_0:
$(find ~/boost_1_69_0 -type f | wc -l)

Count of header files .hpp:
$(find ~/boost_1_69_0 -type f -name "*.hpp" | wc -l)

Count of .cpp files:
$(find ~/boost_1_69_0 -type f -name "*.cpp" | wc -l)

Count of other files:
$(find ~/boost_1_69_0 -type f ! -name "*.hpp" ! -name "*.cpp" | wc -l)

Full path to any.hpp:
$(find ~/boost_1_69_0 -type f -name "any.hpp")

Files with boost::asio:
$(grep -RIl "boost::asio" ~/boost_1_69_0)
EOF
```

Сохранение всех результатов подсчёта и поиска в файл `homework/results.txt`.

## Установка пакетов для сборки

```bash
sudo apt-get update
```

Обновление списка пакетов.

```bash
sudo apt-get install -y build-essential g++ python3
```

Установка инструментов, нужных для компиляции Boost.

## Подготовка Boost к сборке

```bash
cd ~/boost_1_69_0
```

Переход в каталог распакованной библиотеки Boost.

```bash
./bootstrap.sh
```

Подготовка сборочной системы Boost.

## Компиляция Boost

```bash
./b2 -a -j2 link=static threading=multi variant=release --with-system --with-filesystem --with-program_options --with-regex 2>&1 | tee "/home/vboxuser/Рабочий стол/project/projects/ponomaryovmiron_labs/lab01hw/homework/build.txt"
```

Компиляция статических библиотек Boost и сохранение полного вывода сборки в файл `homework/build.txt`.

Параметры команды:
`-a` — пересобрать заново;
`-j2` — использовать 2 потока, чтобы сборка была быстрее и стабильнее;
`link=static` — собрать статические библиотеки;
`threading=multi` — включить многопоточную сборку библиотек;
`variant=release` — собрать release-версию;
`--with-system --with-filesystem --with-program_options --with-regex` — собрать только нужные библиотеки, чтобы не компилировать весь Boost.

## Добавление пояснения в build.txt

```bash
cd "/home/vboxuser/Рабочий стол/project/projects/ponomaryovmiron_labs/lab01hw"
```

Переход в репозиторий homework.

```bash
sed -i '1i Boost compilation output\nCommand: ./b2 -a -j2 link=static threading=multi variant=release --with-system --with-filesystem --with-program_options --with-regex\n' homework/build.txt
```

Добавление в начало файла `build.txt` команды, которой выполнялась компиляция.

```bash
ls -lh homework/build.txt
```

Проверка, что файл `build.txt` создан.

```bash
head -n 20 homework/build.txt
```

Просмотр первых строк файла с выводом компиляции.

```bash
tail -n 20 homework/build.txt
```

Просмотр последних строк файла с выводом компиляции.

## Копирование статических библиотек

```bash
mkdir -p ~/boost-libs
```

Создание папки для скомпилированных статических библиотек.

```bash
find ~/boost_1_69_0/stage/lib -type f -name "*.a" -exec cp {} ~/boost-libs/ \;
```

Копирование всех скомпилированных статических библиотек `.a` в папку `~/boost-libs`.

```bash
ls -lh ~/boost-libs
```

Проверка списка скопированных библиотек.

## Подсчёт размера библиотек

```bash
du -h ~/boost-libs/*
```

Вывод размера каждого файла в папке `~/boost-libs`.

```bash
du -h ~/boost-libs/* | sort -hr | head -n 10
```

Поиск топ-10 самых тяжёлых файлов в папке `~/boost-libs`.

## Сохранение результатов по библиотекам

```bash
cd "/home/vboxuser/Рабочий стол/project/projects/ponomaryovmiron_labs/lab01hw"
```

Переход в папку репозитория.

```bash
cat > homework/boost-libs.txt <<EOF
Boost static libraries:
$(ls -lh ~/boost-libs)

Disk usage of each file:
$(du -h ~/boost-libs/*)

Top 10 biggest files:
$(du -h ~/boost-libs/* | sort -hr | head -n 10)
EOF
```

Сохранение списка библиотек, размера каждого файла и топ-10 самых тяжёлых файлов в `homework/boost-libs.txt`.

## Краткое описание homework

```bash
cat > homework/README.md <<'EOF'
# Homework

В работе была скачана библиотека Boost 1.69.0.

Были выполнены действия:
- распаковка архива;
- подсчёт файлов в директории Boost;
- подсчёт заголовочных файлов `.hpp`;
- подсчёт файлов `.cpp`;
- поиск файла `any.hpp`;
- поиск файлов с упоминанием `boost::asio`;
- сборка статических библиотек Boost;
- сохранение вывода компиляции;
- копирование библиотек в `~/boost-libs`;
- подсчёт размера библиотек;
- поиск 10 самых больших файлов.
EOF
```

Создание краткого описания выполненного домашнего задания.

## Проверка файлов

```bash
find homework -type f -print
```

Проверка, какие файлы были созданы в папке `homework`.

```bash
cat homework/results.txt
```

Просмотр файла с результатами подсчёта и поиска.

```bash
cat homework/boost-libs.txt
```

Просмотр файла с размерами библиотек.

## Отправка на GitHub

```bash
git status
```

Проверка состояния репозитория.

```bash
git add homework/README.md homework/results.txt homework/boost-libs.txt homework/build.txt
```

Добавление файлов homework в Git.

```bash
git commit -m "complete boost homework"
```

Создание коммита с выполненным домашним заданием.

```bash
git push -u origin main
```

Отправка изменений в репозиторий GitHub.
Все выводы смотреть в папке homework из репозитория!
