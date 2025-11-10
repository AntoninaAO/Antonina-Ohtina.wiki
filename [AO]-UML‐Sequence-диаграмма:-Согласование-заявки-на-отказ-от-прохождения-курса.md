**UML-Sequence диаграмма: Согласование заявки на отказ от прохождения курса**

**Сценарий:**
1. Администратор нажимает ссылку на заявку для согласования.
2. Frontend запрашивает у Backend данные о заявке.
3. Backend запрашивает данные в БД, проверяет статус заявки и возвращает данные на Frontend.
4. Frontend отображает форму согласования заявки на возврат.
5. Администратор заполняет в форме согласования заявки необходимые поля.
   Администратор принимает решение по заявке:
> 6. Cогласовать заявку.
> 7. Отклонить заявку.
> 8. Направить заявку на уточнение.



<img width="1463" height="2353" alt="Согласование заявки на отказ от прохождение курса" src="https://github.com/user-attachments/assets/41db4f38-60b8-4b0b-a20a-7ef21f7d8b20" />


https://www.plantuml.com/


**Исходный код**

````
@startuml
skinparam responseMessageBelowArrow true
skinparam sequenceMessageAlign center
hide footbox
box  "Пользователи"
  actor Администратор as admin
end box
box  "Системы"
  participant "Веб-приложение \nАдминистратора" as frontend
  participant "Backend" as backend
end box
box  "Базы данных"
  database "Основная БД" as db
end box
box  "Брокеры сообщений"
  queue "Сервис отправки\nуведомлений" as message_system
end box
box  "Пользователи"
  actor Студент as student
end box
admin -> frontend : Нажать ссылку на заявку
activate admin
activate frontend
frontend -> backend : Запросить данные заявки \nGET /refusals/{refusalId}
activate backend
backend -> db : Запросить данные завки
activate db
db --> backend : Данные заявки
deactivate db
backend -> backend : Проверить статус заявки \n("На согласовании")
activate backend
deactivate backend
backend --> frontend : Данные заявки
deactivate backend
frontend --> admin : Форма согласования заявки
deactivate admin
group Согласовать заявку
  admin -> frontend : Заполнить поля формы, \nсогласовать заявку
activate admin
  frontend -> frontend : Проверить обязательные поля
  activate frontend
  deactivate frontend
  frontend -> frontend : Проверить корректность данных
  activate frontend
  deactivate frontend
  frontend -> backend : Согласовать завку \nPATCH /refusals/{refusalId}/approve
  activate backend
  backend -> backend : Проверить обязательность \nи корректность данных
  activate backend
  deactivate backend
  backend -> db : Обновить данные заявки, \nизменить статус на "Согласована"
  activate db
  db --> backend : OK
  deactivate db
  backend -> message_system : Отправить Студенту уведомление
  activate message_system
  message_system -> student : Уведомление о \nсогласовании заявки
  activate student
  deactivate student
  message_system --> backend : OK
  deactivate message_system
  backend -> db : Проверить, что доступ \nСтудента к курсу ограничен
  activate db
  db --> backend : OK
  deactivate db
  backend -> backend : Инициировать возврат средств
  activate backend
  deactivate backend
  backend --> frontend : Успешное согласование
  deactivate backend
  frontend -> admin : Сообщение "Заявка №X согласована..."
  deactivate admin
end
group Отклонить заявку
  admin -> frontend : Заполнить поля формы, \nотклонить заявку
  activate admin
  frontend -> frontend : Проверить обязательные поля
  activate frontend
  deactivate frontend
  frontend -> frontend : Проверить корректность данных
  activate frontend
  deactivate frontend
  frontend -> backend : Отклонить заявку \nPATCH /refusals/{refusalId}/cancel
  activate backend
  backend -> backend : Проверить обязательность \nи корректность данных
  activate backend
  deactivate backend
  backend -> db : Обновить данные заявки, \nизменить статус на "Отклонена"
  activate db
  db --> backend : OK
  deactivate db
  backend -> message_system : Отправить Студенту уведомление
  activate message_system
  message_system -> student : Уведомление об \nотклонении заявки
  activate student
  deactivate student
  message_system --> backend : OK
  deactivate message_system
  backend -> db : Восстановить доступ Студента к курсу
  activate db
  db --> backend : OK
  deactivate db
  backend --> frontend : Успешное отклонение
  deactivate backend
  frontend --> admin : Сообщение "Заявка №X отклонена..."
  deactivate admin
end
group На уточнение
  admin -> frontend : Отправить заявку на уточнение
  activate admin
  frontend -> frontend : Открыть окно для ввода вопроса по заявке
  activate frontend
  deactivate frontend
  frontend --> admin : Окно для ввода вопроса по заявке
  deactivate frontend
  deactivate admin
  admin -> frontend : Ввести вопрос по заявке и \nнажать кнопку подтверждения
  activate admin
  activate frontend
  frontend -> backend : Запросить уточнения по заявке \nPATCH /refusals/{refusalId}/review
  activate backend
  backend -> db : Обновить данные заявки, \nизменить статус на "На уточнении"
  activate db
  db --> backend : OK
  deactivate db
  backend -> message_system : Отправить Студенту уведомление
  activate message_system
  message_system -> student : Уведомление о получении \nвопроса по заявке
  activate student
  deactivate student
  message_system --> backend : OK
  deactivate message_system
  backend --> frontend : Успешный запрос уточнений
  deactivate backend
  frontend -> admin : "Запрошены уточнения по Заявке №X..."
  deactivate frontend
  deactivate admin
end
@enduml````