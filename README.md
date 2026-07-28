# Цель: Практическое применение навыков работы с инфраструктурой как код (IaC) с использованием Terraform.
Задание: В обычном домашнем задании вам предстоит попрактиковаться в развертывании веб-сервера с использованием инструмента Terraform. Вы создадите и создадите виртуальную инфраструктуру в облаке для размещения простого веб-сайта. Задание раздела на нескольких экземплярах, каждый из которых представляет собой этап развертывания веб-сервера.

<img width="1388" height="846" alt="image" src="https://github.com/user-attachments/assets/5196a6ad-745b-4a1e-811f-534edafb6b12" />

Первый делом регистрирую провайдера, создаю сеть, подсеть и группу безопасности сразу создаю правила ingress 22-ssh, 80-http, 443-https далее для притягивания сертификата tls

<img width="1299" height="867" alt="image" src="https://github.com/user-attachments/assets/46daf4e9-8e4b-49cb-bd36-83de47c21e06" />

Вторым шагом настраиваю исходящий трафик и создаю базовую vm, в metadata кладу ключ и userdata шаблон cloud-init далее через этот шаблон устанавливаю nginx

allow_stopping_for_update = true - нужен для защиты от пересоздания vm если внести изменения он остановит машину внесет изменений и запустит заново

<img width="1293" height="812" alt="image" src="https://github.com/user-attachments/assets/17cbf58b-fc00-439d-9ee9-5649b26fa56e" />

outputs.tf тут ничего не изменилось с прошлых заданий за исключением вывода url чтоб сразу получить айпи адрес для подключения

<img width="1289" height="837" alt="image" src="https://github.com/user-attachments/assets/8b4d2771-4b6d-4fd1-9f1c-37940a11f6d3" />

Устанавливаю директиву cloud-init и устанавливаю nginx, создаю конфиг nginx с редиректом на https 443

<img width="1228" height="593" alt="image" src="https://github.com/user-attachments/assets/a7cbf36f-1e1e-4ac5-a026-06ce2bcb8fdd" />

Генерирую сертификат самоподписанный, удаляю default конфиг и прокидываю ссылку в enabled.

<img width="1311" height="824" alt="image" src="https://github.com/user-attachments/assets/91023752-36b1-4d6d-95e6-660298804feb" />
|
|
<img width="1901" height="958" alt="image" src="https://github.com/user-attachments/assets/ea44bdec-d04c-4d51-b961-68bea47371fc" />

Удачный apply инфраструктура поднялась, получил доступ по ssh ключу, сразу открыл access лог и с основной oc прошёл по адресу статика отдается https редирект работает и логи пошли

<img width="758" height="516" alt="image" src="https://github.com/user-attachments/assets/b087c641-8ebe-4a6a-9807-506f0f1ca96f" />



