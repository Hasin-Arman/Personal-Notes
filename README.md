# Personal-Notes
Q : How celery , celery-beat and rabbitMQ works togather?
Ans :                       ┌───────────────────────────────┐
                      │        Django Project          │
                      │  myproject/                    │
                      │   ├─ settings.py               │
                      │   ├─ celery.py   ← Celery App  │
                      │   ├─ __init__.py                │
                      └──────────────┬─────────────────┘
                                     │
         ┌───────────────────────────┴──────────────────────────┐
         │                  Django Apps                          │
         │  app1/          app2/            app3/                │
         │   ├─ tasks.py    ├─ tasks.py      ├─ tasks.py          │
         │   │ @shared_task │ @shared_task   │ @shared_task       │
         └──────────────────┴────────────────┴───────────────────┘
                                     │
                                     ▼
                          Celery `autodiscover_tasks()`
                          scans every INSTALLED_APP
                          for `tasks.py` files.

                                     │
                                     ▼
 ┌───────────────────────────────────────────────────────────────────┐
 │ Celery Worker (`celery -A myproject worker --loglevel=info`)       │
 │   1. Connects to RabbitMQ broker                                   │
 │   2. Listens for queued tasks                                      │
 │   3. Executes them in background                                   │
 └───────────────────────────────────────────────────────────────────┘

                                     │
                                     ▼
 ┌───────────────────────────────────────────────────────────────────┐
 │ RabbitMQ (Broker)                                                   │
 │   - Holds the task queue                                             │
 │   - Receives tasks from Django (`task.delay()`)                      │
 │   - Delivers tasks to Celery Workers                                 │
 └───────────────────────────────────────────────────────────────────┘

                                     ▲
                                     │
 ┌───────────────────────────────────────────────────────────────────┐
 │ Celery Beat (`celery -A myproject beat`)                            │
 │   - Uses `django_celery_beat` or in-code `app.conf.beat_schedule`   │
 │   - Pushes periodic tasks into RabbitMQ                             │
 └───────────────────────────────────────────────────────────────────┘
