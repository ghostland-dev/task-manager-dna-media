# Task Manager

A collaborative task manager built with Symfony 7 for a technical test.

![Screenshot](image-3.png)

## Features

- Registration and sign-in
- Create, assign and follow tasks
- Overdue tasks and statistics
- JSON endpoints for the task list
- Notifications

## Tech stack

Symfony 7, Doctrine, Twig, PHPUnit.

## Getting started

```bash
git clone https://github.com/ghostland-dev/task-manager-dna-media.git
cd task-manager-dna-media
composer install
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load
symfony serve
```

Set `DATABASE_URL` in `.env.local` first.

## Author

**Ismail Mouyahada**, software and DevOps engineer

- [GitHub](https://github.com/ghostland-dev)
- [LinkedIn](https://www.linkedin.com/in/ismail-mouyahada/)
- [Website](https://www.ismail-mouyahada.com)
