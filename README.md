# Домашнее задание к занятию «GitLab»

## Задание 1

![Настройки раннера 1](https://github.com/sergey-selivanov-png/gitlab1/blob/main/images/p1.jpg)
![Настройки раннера 2](https://github.com/sergey-selivanov-png/gitlab1/blob/main/images/p2.jpg)

## Задание 2

![Настройки раннера 1](https://github.com/sergey-selivanov-png/gitlab1/blob/main/images/р3.jpg)

### Файл `.gitlab-ci.yml`

Вот содержимое файла `.gitlab-ci.yml`:

```yaml
stages:
  - test
  - build

test:
  stage: test
  image: golang:1.17
  script: 
    - go test .

build:
  stage: build
  image: docker:latest
  script:
    - docker build .
