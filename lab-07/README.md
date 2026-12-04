# Лабораторна робота №7 — Оркестрація контейнерів

**Артем Фівко** · DevOps · Wishlist

Розгорнув Wishlist із лабораторної №6 у k3d. Кластер має одну серверну ноду й два агенти. Kubernetes запускає дві копії API, UI, PostgreSQL зі сховищем PVC і Redis. Alembic Job завершується перед оновленням API. Traefik маршрутизує запити до UI та API.

- [Реалізація в wishlist-api, PR №16](https://github.com/sarccasm/wishlist-api/pull/16)
- [Звіт K8S.md із командами, схемою, замірами й результатами](https://github.com/sarccasm/wishlist-api/blob/b2420ba12a8e123d378d7b11a2200ceb19671390/K8S.md)
- [Успішна перевірка фінальної версії в GitHub Actions](https://github.com/sarccasm/wishlist-api/actions/runs/47426437609)
- [Журнал шести експлуатаційних сценаріїв](https://github.com/sarccasm/wishlist-api/actions/runs/47424164127/job/145360215774)

## Результати

На раннері GitHub Actions чистий запуск до відповіді API зайняв **74 секунди**. Перевірка підтвердила роботу API й прямого маршруту UI через Ingress. Валідатор також відхилив навмисно зіпсований Deployment.

| Сценарій | Невдалі запити |
| --- | ---: |
| Оновлення API | 3 із 220 |
| Відкат | 1 із 146 |
| Видалення API-пода | 3 із 61 |
| Вимкнення Redis | 0 із 29 |
| Зупинка агента PostgreSQL на 6 хвилин | 2480 із 2488 |
| Зменшення ліміту пам’яті API до 8 MiB | 0 із 594 |

Рядок у PostgreSQL зберігся після видалення пода та повернення агента. При 8 MiB нова копія API отримала `OOMKilled`, а старі готові копії продовжили обробляти трафік.

## Відтворення

У корені гілки `lab-07-kubernetes` репозиторію `wishlist-api`:

```bash
bash k8s/up.sh
bash k8s/down.sh
```

Для локального запуску потрібні робочий Linux-рушій Docker, k3d, kubectl, Bash, curl та OpenSSL. Підтверджені результати отримано на тимчасовому кластері GitHub Actions. Перевірка CI працює на pull request. Для блокування злиття при її помилці потрібне окреме правило захисту `main`.
