* Распараллеливание тестов
* Тесты на клиент
* Tarantool в качестве бекэнда для nginx
* Коннектор на Lua (обертка над коннектором на C) - Может выносят box.net.box из tarantool.
* Бенчмарк памяти используя YCSB
* Фиксить коннектор Python.
    1. Добавить оставшиеся операции в Update
    2. Переписать Request, Response
    3. FreeBSD, recv and 0
    4. read_response and broken connection
    5. https://jira.mail.ru/browse/OPENTAR-46
* Фиксить тестовую систему
    1. GDB - tarantool
    2. session test - tnt1
    3. научить подчищать за собой
    4. make test-force + сводка.
https://blueprints.launchpad.net/tarantool/+spec/test-sumary-in-test-force
* Переоформить YCSB бенчмарк.