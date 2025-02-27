3. Долгоживущие активные транзакции
Позволяет найти транзакции, которые работают слишком долго и могут блокировать автовакуум.

sql
Копировать
Редактировать
SELECT 
    pid, 
    age(backend_xmin) AS xmin_age,
    age(backend_xid) AS xid_age,
    state, 
    query, 
    now() - xact_start AS duration
FROM pg_stat_activity
WHERE backend_xid IS NOT NULL
ORDER BY duration DESC;