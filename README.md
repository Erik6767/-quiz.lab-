# -quiz.lab-
<img width="1917" height="807" alt="Снимок экрана 2026-12-10 221508" src="https://github.com/user-attachments/assets/962f84b0-d56d-4d9c-a161-ab52cad953b9" />
<img width="1917" height="1197" alt="Снимок экрана 2026-12-10 221420" src="https://github.com/user-attachments/assets/cac6becc-d309-47ff-b20b-453d4bb9820c" />
<img width="1916" height="1097" alt="Снимок экрана 2026-12-10 222451" src="https://github.com/user-attachments/assets/5991bb05-3774-4441-b88b-66fb1ac0e7a7" />
 Запустил скрипт подготовки без прав администратора , как того требуют правила. Он создал локальный Git-репозиторий приложения, скрипт выпуска второй версии и скрипт проверки
 

 sudo apt update — скачивает свежий список доступных программ из репозиториев Ubuntu.
 
 sudo apt install -y nginx ufw — устанавливает веб-сервер nginx и файрвол ufw 
 
 sudo systemctl enable --now nginx — сразу запускает службу nginx (--now) и добавляет её в автозагрузку при включении компьютера (enable)
 
 curl -I http://localhost — запрашивает только заголовки страницы с локального сервера; ответ 200 OK доказывает, что nginx работает на 80-м порту.

 <img width="1917" height="1197" alt="Снимок экрана 2026-12-10 221420" src="https://github.com/user-attachments/assets/f1d8b328-93c2-49cf-ac81-fc07096a052f" />

 grep -q "quiz.lab" /etc/hosts — тихо (-q = quiet) проверяет, нет ли уже слова quiz.lab в этом файле.
 Файл /etc/hosts — это локальная адресная книга системы. Компьютер проверяет её до того, как идти в интернет к DNS-серверам.

 Команда echo ... | sudo tee -a /etc/hosts дописывает в конец файла строчку 127.0.0.1 quiz.lab www.quiz.lab от имени администратора.
 getent hosts quiz.lab проверяет, что система теперь знает этот адрес и направляет его на 127.0.0.1 (на саму себя)
 
 

 





