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
    1. _научить подчищать за собой_
    2. перевести бэкенд BoxConnection на питоновский коннектор
* Переоформить YCSB бенчмарк.
* tarantool command line client - optional binary port

* почитать прикладную криптографию и всяких книжек/мануалов на тему secure code programming, относящиеся к C (Шнайер...)