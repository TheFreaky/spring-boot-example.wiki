## 1. Добавляем ключ репозитория

```
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
```

## 2. Вставляем адрес репозитория в файл sources.list

```
echo deb http://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list
```

## 3. устанавливаем Jenkins

```
sudo apt-get update
sudo apt-get install jenkins
```

## 4. Запуск

```
sudo systemctl start jenkins
```

## 5. Проверить запущен ли

```
sudo systemctl status jenkins
```

## 6. Настройка брандмауэра

```
sudo ufw allow 8080
```

## 7. Настройка Jenkins

Зайти на http://ip_address:8080

## 8. Пароль

Посмотреть пароль:

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Вставить пароль в форму.

## 9. Выбираем учетную записи

- Install suggested plugins
- Continue as admin
- Start using Jenkins

## 10. Добавляем плагин

- Настроить Jenkins
- Управление плагинами
- Доступные 
- Фильтр: script
- выбрать PostBuildScript
- Загрузить и установить после перезагрузки
- Перезапустить Jenkins по окончанию установки и отсутствии активных задач

## 11. Логин: admin , пароль из пункта 8

## 12. Настраиваем Maven

- Настроить Jenkins
- Конфигурация глобальных инструментов
- Maven
- имя: Maven
- снять галочку Install automatically
- MAVEN_HOME: /usr/share/maven
- Save

## 13. создать новую задачу

 - Создать Item 
 - Создайте новую задачу 
 - Spring Boot Example 
 - Создать задачу со свободной конфигурацией
 - Ok 

## 14. Настройка Github
1.
- Отмечаем GitHub project
- Вставляем ссылку (https://github.com/TheFreaky/spring-boot-example)
2. Управление исходным кодом
- Отмечаем git
- Вставляем ссылку (https://github.com/TheFreaky/spring-boot-example.git)
- Нажимаем Ad
- Jenkins
- Username и Password из пункта 6
- Add
- Credentials: admin/******

3. Триггеры сборки
- Отмечаем GitHub hook trigger for GITScm polling


## 15. Настраиваем сборку

1. Сборка
- Добавить шаг сборки
- Вызвать цели Maven верхнего уровня
- Цели: clean package

2. Послесборочные операции
- Добавить шаг после сборки
- Execute Scripts
- Add post build step
- Add build step
- Выполнить команду shell
- Команда
```
kill -9 `ps -ef | grep "java -jar -Xms256m -Xmx1024m ./target/spring-boot-example-0.1" | grep -v grep | awk '{ print $2 }'` || true
nohup java -jar -Xms256m -Xmx1024m ./target/spring-boot-example-0.1.jar --spring.profiles.active=server &
```
- Add build step
- Set build status to "pending" on GitHub commit
- Сохранить
