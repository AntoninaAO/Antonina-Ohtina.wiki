**ER-диаграмма физической модели БД платформы U-verse**

[https://github.com/AntoninaAO/Antonina-Ohtina/blob/main/[AO] ERD_database_U-Verse.png](https://github.com/AntoninaAO/Antonina-Ohtina/blob/main/%5BAO%5D%20ERD_database_U-Verse.png)


** **
[https://www.dbdiagram.io/d/[AO]-DB-U-Verse-69130f786735e111703c2d2a](https://www.dbdiagram.io/d/%5BAO%5D-DB-U-Verse-69130f786735e111703c2d2a)


**Исходный код**

````
Table category {
  id uuid [primary key, not null, unique]
  name varchar[64] [not null, unique]
  description varchar[256] [not null]
  created_at timestamptz [not null]
}
Table role {
  id uuid [primary key, not null, unique]
  name varchar[16] [not null, unique]
  description varchar[256] [not null]
  access_id uuid [not null, note: 'Права доступа для роли']
  created_at timestamptz [not null]
  updated_at timestamptz [not null]
}
Table employee {
  id uuid [primary key, not null, unique]
  last_name varchar[128] [not null]
  first_name varchar[128] [not null]
  middle_name varchar[128]
  gender char[1] [not null, note: 'мужской - m, женский - f']
  birth_date date 
  application_id uuid [note: 'Ссылка на заявку преподавателя']
  role_id uuid [ref: > role.id, not null]
  phone varchar[24] [not null, unique]
  email varchar[128] [not null, unique]
  password varchar[256] [not null]
  is_active bool [not null, default: true]
  country_id uuid [note: 'Идентификатор страны из справочника']
  city_id uuid [note: 'Идентификатор города из справочника']
  timezone varchar[64] [not null, default: 'Europe/Moscow']
  avatar_url text
  created_at timestamptz [not null]
  updated_at timestamptz [not null]
  payment_details text
}
Table student {
  id uuid [primary key, not null, unique]
  last_name varchar[128] [not null]
  first_name varchar[128] [not null]
  middle_name varchar[128]
  gender char[1] [not null, note: 'мужской - m, женский - f']
  birth_date date
  personal_info varchar[2048] [note: 'Прочая информация о Студенте, если необходимо']
  phone varchar[24] [not null, unique]
  email varchar[128] [not null, unique]
  email_verified boolean [not null, default: false]
  password varchar[256] [not null]
  is_active boolean [not null, default: true]
  unsubscribe_from_emails boolean [not null, default: false]
  country_id uuid [note: 'Идентификатор страны из справочника']
  city_id uuid [note: 'Идентификатор города из справочника']
  timezone varchar[64] [not null, default: 'Europe/Moscow']
  locale char[5] [not null, default: 'ru_RU', note: 'Настройка языка интерфейса и сообщений, формат в соответствии с ISO/IEC 15897, на этапе MVP только \'ru_RU\'']
  avatar_url text
  created_at timestamptz [not null]
  updated_at timestamptz [not null]
}
Table course {
  id uuid [primary key, not null, unique]
  title varchar[64] [not null]
  category_id uuid [ref: > category.id, not null]
  level varchar[64] [not null, note: 'Уровень курса: с нуля, с опытом и т.п.']
  short_description varchar[512] [not null]
  full_description varchar[4096] [not null]
  duration interval [not null, note: 'Период обучения']
  access_period interval [not null, note: 'Период доступа к материалам курса после завершения обучения']
  moderator_id uuid [ref: > employee.id, not null]
  created_at timestamptz [not null]
  moderated_at timestamptz [note: 'Дата подтверждения курса модератором']
  updated_at timestamptz [not null] 
  status_id uuid [ref: > status.id, not null]
  cover_url text
  landing text
  graduation_work_id uuid [note: 'Ссылка на описание выпускной работы, если требуется']
}
Table entity_type {
  id uuid [primary key, not null, unique]
  name varchar[64] [not null, unique]
  created_at timestamptz [not null]
}
Table status {
  id uuid [primary key, not null, unique]
  name varchar[64] [not null]
  entity_type_id uuid [ref: > entity_type.id, not null]
  description varchar[512] [not null]
  created_at timestamptz [not null]
}
Table flow {
  id uuid [primary key, not null, unique]
  course_id uuid [ref: > course.id, not null]
  number int [not null]
  title varchar[16] [note: 'Название потока'] 
  type varchar[16] [not null, note: 'Тип потока: по расписанию, свободный']
  start_date timestamptz [not null]
  end_date timestamptz [not null]
  max_students int [not null, note: 'Максимальное количество Студентов в потоке']
  is_active boolean [not null, default: true]
}
Table module {
  id uuid [primary key, not null, unique]
  course_id uuid [ref: > course.id, not null]
  number int [not null]
  title varchar[256] [not null]
  description varchar[512] [not null]
  duration interval [not null]
  number_of_lessons int [not null]
  number_of_homeworks int [not null]
  access_condition varchar[16] [not null, note: 'Условия открытия: по расписанию, по порядку, без ограничений']
  created_at timestamptz [not null]
  updated_at timestamptz [not null]
  is_active boolean [not null, default: true]  
}
Table lesson {
  id uuid [primary key, not null, unique]
  module_id uuid [ref: > module.id, not null]
  type varchar[16] [not null, note: 'Тип урока: онлайн, офлайн']
  number int [not null]
  title varchar[256] [not null]
  short_description varchar[256] [not null]
  full_description varchar[4096] [not null]
  created_at timestamptz [not null]
  updated_at timestamptz [not null]
  mentor_id uuid [ref: > employee.id, not null, note: 'Только для онлайн уроков']
  webinar_url text [unique]
  exercise boolean [not null]
  is_active boolean [not null, default: true]
}
Table schedule {
  id uuid [primary key, not null, unique]
  flow_id uuid [ref: > flow.id, not null]
  lesson_id uuid [ref: > lesson.id, not null]
  date timestamptz [not null, note: 'Для онлайн-уроков - дата проведения, для офлайн-уроков, открываемых по расписанию, дата открытия']
}
Table terms {
  id uuid [primary key, not null, unique, note: 'Уникальный идентификатор условий оплаты']
  course_id uuid [ref: > course.id, not null, note: 'Курс, к которому относятся условия оплаты']
  name varchar[128] [not null, note: 'Название условий оплаты, например: полная оплата, внутренняя рассрочка, летняя акция, индивидуальное предложение для <ФИО>']
  type varchar[16] [not null, note: 'Тип условий оплаты: индивидуальные, для всех']
  promo_code varchar[16] [note: 'Промокод для индивидуальных условий оплаты']
  begin_date timestamptz [not null, note: 'Дата начала действия']
  end_date timestamptz [not null, note: 'Дата окончания действия']
  tariff varchar[64] [not null, note: 'Название тарифа обучения']
  price int [not null, note: 'Базовая цена курса, в копейках']
  currency char[3] [not null, default: 'RUB', note: 'Трехбуквенный код валюты в формате ISO-4217']
  discount decimal[3,1] [not null, default: 0.0, note: 'Размер скидки в процентах']
  discount_value int [not null, default: 0, note: 'Абсолютный размер скидки, в копейках']
  installment boolean [not null, default: false, note: 'Признак оплаты в рассрочку']
  duration int [not null, default: 0, note: 'Период рассрочки, месяцы']
  payment int [not null, default: 0, note: 'Сумма ежемесячного платежа, в копейках']
  due_date timestamptz [note: 'Предельный срок оплаты']
}
Table order {
  id uuid [primary key, not null, unique, note: 'Уникальный идентификатор заказа на курс']
  student_id uuid [ref: > student.id, not null, note: 'Ссылка на Студента, оформишего заказ']
  flow_id uuid [ref: > flow.id, not null, note: 'Ссылка на поток курса']
  status_id uuid [ref: > status.id, not null, note: 'Ссылка на значение статуса заказа']
  terms_id uuid [ref: > terms.id, not null, note: 'Сссылка на условия оплаты']
  created_at timestamptz [not null, note: 'Время создания заказа']
  number varchar[16] [not null, unique, note: 'Внутренний номер заказа / выставленного счета']
  external_id varchar[64] [unique, note: 'Идентификатор счета в ЮКасса']
  invoice_url varchar[2048] [unique, note: 'URL страницы счета в ЮКасса, передаваемый для оплаты']
  amount int [not null, note: 'Сумма первого платежа для выставления счета в ЮKassa, в копейках']
  currency char[3] [not null, note: 'Трехбуквенный код валюты в формате ISO-4217']
  email_for_receipt varchar[128] [note: 'Электронная почта плательщика для отправки чека через Чеки от ЮKassa']
  description varchar[128] [not null, note: 'Описание транзакции (название курса, номер счета), для отражения в платежной форме и чеке']
  expires_at timestamptz [not null, note: 'Срок действия счета для оплаты в ЮKassa']
  cancellation_party varchar[16] [note: 'Инициатор отмены счета (статус счета canceled): продавец - merchant, ЮKassa - yoo_money']
  cancellation_reason varchar[64] [note: 'Причина отмены счета в ЮKassa'] 
  payment_method varchar[64] [note: 'Идентификатор сохраненного способа оплаты в ЮKassa для проведения реккурентных платежей']
  access_date timestamptz [note: 'Дата предосталения доступа к материалам курса']
  certificate_id uuid [unique, note: 'Идентификатор сертификата, выданного по итогам курса']
  admin_id uuid [ref: > employee.id, note: 'Ссылка на сотрудника-Администратора, создавшего заказ']
  updated_at timestamptz [not null, note: 'Время последнего изменения данных заказа']
}
Table student_lesson {
  id uuid [primary key, not null, unique]
  student_id uuid [ref: > student.id, not null]
  lesson_id uuid [ref: > lesson.id, not null]
  state varchar[16] [not null, default: 'не начат', note: 'Статус просмотра урока Студентом: не начат, в процессе, просмотрен']
  updated_at timestamptz [not null]
}
Table payment {
  id uuid [primary key, not null, unique, note: 'Уникальный идентификатор платежа']
  order_id uuid [ref: > order.id, not null, note: 'Ссылка на заказ на курс']
  status_id uuid [ref: > status.id, not null, note: 'Ссылка на значение статуса платежа']
  amount int [not null, note: 'Сумма платежа, в копейках']
  currency char[3] [not null, note: 'Трехбуквенный код валюты в формате ISO-4217']
  created_at timestamptz [not null, note: 'Время создания платежа']
  captured_at timestamptz [note: 'Время подтверждения платежа']
  income_amount int [note: 'Полученная сумма (за вычетом комиссии ЮKassa), в копейках']
  payment_type varchar[16] [note: 'Использованный способ оплаты']
  description varchar[128] [note: 'Описание транзакции']
  cancellation_party varchar[16] [note: 'Инициатор отмены платежа (статус платежа canceled): продавец - merchant, ЮKassa - yoo_money, любые иные участники процесса платежа - payment_network']
  cancellation_reason varchar[32] [note: 'Причина отмены платежа в ЮKassa']
  receipt_registration varchar[16] [note: 'Статус регистрации чека']
  receipt_fee int [note: 'Сумма комиссии за отправку чека, в копейках']
  updated_at timestamptz [not null, note: 'Время последнего изменения данных платежа']
}
Table refund {
  id uuid [primary key, not null, unique, note: 'Уникальный идентификатор заявки на отказ']
  order_id uuid [ref: > order.id, not null, note: 'Ссылка на заказ на курс']
  number int [not null, unique, note: 'Номер заявки']
  created_at timestamptz [not null, note: 'Время создания заявки']
  status_id uuid [ref: > status.id, not null, note: 'Ссылка на значение статуса заявки']
  reason varchar[64] [not null, note: 'Причина отказа от курса']
  reason_comment varchar[512] [note: 'Пояснения к причине отказа от курса']
  comment varchar[1024] [note: 'Комментарий Студента']
  admin_id uuid [ref: > employee.id, note: 'Ссылка на сотрудника-Администратора']
  amount int [not null, note: 'Сумма возврата, рассчитанная автоматически, в копейках']
  amount_confirmed int [note: 'Сумма возврата, подтвержденная администратором, в копейках']
  other_costs int [note: 'Иные расходы платформы по договору со Студентом, в копейках']
  disagreement_reason varchar[1024] [note: 'Причина отклонения заявки']
  admin_comment varchar[1024] [note: 'Комментарий Администратора']
  confirmed_at timestamptz [note: 'Время подтверждения заявки']
  updated_at timestamptz [not null, note: 'Время последнего изменения данных заявки']
}
Table course_and_flow_mentor {
  id uuid [primary key, not null, unique]
  mentor_id uuid [ref: > employee.id, not null]
  course_id uuid [ref: > course.id, not null]
  flow_id uuid [ref: > flow.id, not null]
  type varchar[16] [not null, note: 'Тип преподавателя на потоке: основной, дополнительный']
  no_change boolean [not null, default: false, note: 'Признак запрета на редактирование материалов курса, только для дополнительных преподавателей']
  reward decimal[3,1] [not null, note: 'Размер вознаграждения преподавателя, в процентах']
  created_at timestamptz [not null]
  is_active bool [not null, default: true]
}
````