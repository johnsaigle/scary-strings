# Web application error messages

Strings that appear in HTTP responses when an application leaks stack traces,
debug pages, or database errors. Intended for black-box testing, e.g. as a
Burp Suite match list, rather than source review.

- `errors-legacy`: imported from SecLists
  [`Pattern-Matching/errors.txt`](https://github.com/danielmiessler/SecLists/blob/master/Pattern-Matching/errors.txt)
  (MIT), minus the bare entries `error` and `line`, which match nearly every page.
  Mostly ASP/.NET, PHP and ODBC/JDBC-era errors.
- `errors-modern`: Python (Django, Flask/Werkzeug), Node (Express, Prisma,
  Sequelize), Go, Java (Spring, Tomcat, Hibernate), Rails, ASP.NET, Laravel/Symfony
  and Rust panics.
