# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
docker compose up -d --build   # Start nginx, PHP-FPM, MySQL and phpMyAdmin
docker compose down            # Stop
docker compose logs -f app     # PHP-FPM logs
docker compose exec db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" quiz'   # MySQL shell
```

- App: http://localhost:8880, phpMyAdmin: http://localhost:8888, MySQL from the host: `127.0.0.1:13306` (user `user`, password `pass`)
- There are no tests, linters or CI yet. Check a change by opening the affected pages (or `curl` them) and looking for `Warning`, `Deprecated` or `Fatal error` in the response (`display_errors` is on).
- Backup, restore and schema change commands are in README.md.

## Architecture

Plain PHP pages with no framework and no Composer. nginx (`nginx/nginx.conf`) serves `web/` and passes `*.php` to PHP-FPM, built from `php/Dockerfile`. MySQL is built from `mysql/Dockerfile` with `mysql/my.cnf` (server charset utf8mb4).

- `web/index.html` — menu
- `web/buzzering-quiz.php` — 早押し: types the question out one character at a time; picks from `status != 0`
- `web/training-quiz.php` — 知識: picks from `status = 1`; the `正解した！` and `不正解だった…` buttons send `key` (quiz id) and `result` (1 = right, 2 = wrong) by GET and increment `right_answer_number` / `wrong_answer_number`
- `web/imaging-quiz.php` — shows a random `web/images/*.jpg`; the file name without `.jpg` is the answer
- `web/enjoying-quiz.php` — shows a random question with its answer

Each page opens its own PDO connection to `mysql:host=mysql; dbname=quiz` as root. `mysql` is the db service's `container_name`, not its service name.

### Database

One table, `quiz`: `id`, `quiz_sentence`, `quiz_answer`, `genre`, `level`, `status`, `right_answer_number`, `wrong_answer_number`, `source`. `status` values: `0` (未暗記), `1` (暗記済), `8` (旧情報), `9` (暗記不要). The table is still utf8mb3, so 4-byte characters can't be stored.

## Things to Be Careful About

- `mysql/data` (bind mount, gitignored) is the only copy of the quiz data. Take a dump before deleting, moving or reinitializing it.
- `mysql/init/*.sql` run only when `mysql/data` is empty. A schema change needs a new dated SQL file there and a manual run against the existing database.
- MySQL has GTIDs on, so dumps need `--set-gtid-purged=OFF`. Without it, restoring into the same server fails with ERROR 3546.
- A MySQL major upgrade may not read the old data directory: dump, start from an empty `mysql/data`, then restore.
- When testing against the real data, don't press `正解した！` / `不正解だった…` or request `training-quiz.php?key=...`: it changes the counters.
- Existing pages build SQL by string interpolation and print DB values without escaping. Use prepared statements and `htmlspecialchars` in new code.
- The repository is public. Quiz data (`mysql/data/*`) and images (`web/images/*.jpg`) are gitignored; keep them out of commits.
