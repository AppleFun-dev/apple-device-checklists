# Як дізнатися модель MacBook

Назву моделі MacBook варто знати, коли ви продаєте ноутбук або купуєте вживаний, а також коли підбираєте запчастину. Тут зібрано способи дізнатися модель і серійний номер, які описує Apple, і пояснено, чим відрізняються назва, ідентифікатор моделі та артикул. Майже біля кожного пункту є сторінка підтримки Apple, де це описано.

## Якщо Mac вмикається

1. Відкрийте меню Apple  у куті екрана й виберіть «Про цей комп’ютер». У вікні буде назва моделі та додаткові відомості: чип (на Mac з Intel замість нього вказано «Процесор»), пам’ять, стартовий диск, серійний номер і версія macOS. [Apple](https://support.apple.com/uk-ua/102767)
2. Щоб побачити ідентифікатор моделі, відкрийте «Системну інформацію»: утримуючи клавішу Option, виберіть у меню Apple  пункт «Системна інформація». На бічній панелі натисніть «Обладнання». Праворуч будуть загальна назва моделі, серійний номер, «Ідентифікатор моделі» та «Номер моделі» (артикул). [Apple](https://support.apple.com/uk-ua/102767)
3. Той самий звіт відкривається через «Системні параметри» → «Загальні» → «Інформація» → «Системний звіт». [Apple](https://support.apple.com/uk-ua/guide/mac-help/syspr35536/mac)
4. Знайдіть ідентифікатор моделі або артикул у статті Apple для своєї лінійки: [MacBook Air](https://support.apple.com/uk-ua/102869), [MacBook Pro](https://support.apple.com/uk-ua/108052) чи [MacBook](https://support.apple.com/uk-ua/103257).

## Якщо Mac не вмикається або його немає поруч

- **Нижня панель.** Серійний номер зазвичай надруковано на нижній панелі Mac біля нормативних маркувань. [Apple](https://support.apple.com/uk-ua/102767)
- **Оригінальна упаковка.** Серійний номер може бути на коробці поруч зі штрих-кодом, артикул теж може бути на упаковці. [Apple](https://support.apple.com/uk-ua/102767)
- **Список пристроїв облікового запису Apple.** Увійдіть на [account.apple.com](https://account.apple.com) з будь-якого пристрою й виберіть «Пристрої» на бічній панелі. Якщо Mac є у списку, клацніть його назву: з’являться назва моделі та серійний номер. [Apple](https://support.apple.com/uk-ua/102767), [Apple](https://support.apple.com/uk-ua/102649)
- **Режим відновлення.** Якщо Mac увімкнеться, але не запуститься належним чином, можливо, його вдасться запустити з розділу «Відновлення macOS», а потім відкрити «Термінал» із меню «Утиліти» в розділі «Відновлення». Команда `ioreg -l | grep IOPlatformSerialNumber` покаже серійний номер після «IOPlatformSerialNumber». [Apple](https://support.apple.com/uk-ua/102767)

Коли серійний номер відомий, введіть його на [checkcoverage.apple.com](https://checkcoverage.apple.com/?locale=uk_UA), щоб дізнатися назву моделі. [Apple](https://support.apple.com/uk-ua/102767)

## Назва, ідентифікатор моделі та артикул

Це три різні позначення одного комп’ютера:

- **Назва моделі** — наприклад, «MacBook Air (M1, 2020 р.)». До назви можуть входити розмір екрана, чип або рік. Її показує «Про цей комп’ютер». [Apple](https://support.apple.com/uk-ua/102767), [Apple](https://support.apple.com/uk-ua/102869)
- **Ідентифікатор моделі** — короткий код на кшталт `MacBookAir10,1` чи `Mac14,2`. Він указаний у «Системній інформації». [Apple](https://support.apple.com/uk-ua/102767)
- **Артикул** — номер на кшталт MGN63xx/A, де «xx» залежить від регіону. Він є в «Системній інформації» і може бути на оригінальній упаковці. [Apple](https://support.apple.com/uk-ua/102767)

Є ще одне позначення — номер моделі на кшталт A2337. На сайті Apple з нормативною інформацією він підписаний як «Model»: наприклад, A2337 указано для MacBook Air 13-inch M1, A2681 — для MacBook Air 13-inch M2. [Apple](https://regulatoryinfo.apple.com/rfexposure/model/A2337/en), [Apple](https://regulatoryinfo.apple.com/rfexposure/model/A2681/en) За даними стороннього довідника EveryMac, номер моделі зазвичай розташований на нижній частині ноутбуків MacBook Air і MacBook Pro. [EveryMac](https://everymac.com/mac-identification/how-to-find-apple-model-family-numbers-for-mac-identification.html) Один і той самий номер може траплятися в моделей різних років: наприклад, A1466 указано для MacBook Air (13-inch) і 2015, і 2017 року. [Apple](https://regulatoryinfo.apple.com/rfexposure/model/A1466/en) Практична порада: нижню кришку могли замінити під час ремонту, тому модель надійніше звіряти за серійним номером і даними «Системної інформації».

Кілька прикладів зі списків Apple:

- MacBook Air (M1, 2020 р.) — ідентифікатор `MacBookAir10,1`. [Apple](https://support.apple.com/uk-ua/102869)
- MacBook Air (M2, 2022 р.) — ідентифікатор `Mac14,2`. [Apple](https://support.apple.com/uk-ua/102869)
- MacBook Pro (13 дюймів, M1, 2020 р.) — ідентифікатор `MacBookPro17,1`. [Apple](https://support.apple.com/uk-ua/108052)

Самої назви іноді замало. Наприклад, у списку Apple є два різні MacBook Pro (14 дюймів, 2024 р.): один із чипом M4 та ідентифікатором `Mac16,1`, інший із чипом M4 Pro або M4 Max та ідентифікаторами `Mac16,6`, `Mac16,8`. [Apple](https://support.apple.com/uk-ua/108052) Висновок із цього прикладу: щоб точно визначити модель, наприклад для підбору запчастини, надійніше дивитися на ідентифікатор моделі або серійний номер, а не лише на назву. Сама Apple такого висновку не формулює, але пропонує шукати конкретну назву моделі і за ідентифікатором, і за серійним номером. [Apple](https://support.apple.com/uk-ua/102767)

## Перевірка серійного номера на checkcoverage.apple.com

За словами Apple, серійний номер на [checkcoverage.apple.com](https://checkcoverage.apple.com/?locale=uk_UA) дає змогу знайти назву моделі. [Apple](https://support.apple.com/uk-ua/102767) Крім того, на цьому сайті можна переглянути гарантійне покриття пристрою та покриття AppleCare. [checkcoverage.apple.com](https://checkcoverage.apple.com/?locale=uk_UA)

Є важливий виняток. Якщо під час ремонту Mac замінили материнську плату, серійний номер на корпусі чи упаковці може стати неактуальним. Тоді поточний номер можна дізнатися іншим способом, зокрема в меню «Про цей комп’ютер» або на сайті account.apple.com. Він також може бути в документації до ремонту. [Apple](https://support.apple.com/uk-ua/102767)

## Якщо купуєте вживаний MacBook

- Звірте серійний номер у системі («Про цей комп’ютер» або «Системна інформація») з номером на нижній панелі та на коробці, якщо вона є. Якщо номери не збігаються, одна з можливих причин — заміна материнської плати під час ремонту: тоді номер на корпусі чи упаковці може бути вже неактуальним. [Apple](https://support.apple.com/uk-ua/102767)
- Чип і пам’ять дивіться в «Про цей комп’ютер», а ідентифікатор моделі — в «Системній інформації». Звірте їх із тим, що вказано в оголошенні, і знайдіть ідентифікатор у статті Apple для цієї лінійки. [Apple](https://support.apple.com/uk-ua/102767)
- Якщо на нижній кришці видно номер на кшталт A2337, звірте його з моделлю, яку показують «Про цей комп’ютер» і «Системна інформація». Зважайте, що один номер може належати моделям різних років, а кришку могли замінити під час ремонту, тому в разі розбіжності надійніше орієнтуватися на серійний номер і дані системи (практична порада). [Apple](https://regulatoryinfo.apple.com/rfexposure/model/A1466/en), [EveryMac](https://everymac.com/mac-identification/how-to-find-apple-model-family-numbers-for-mac-identification.html)
- Задіяне та вільне місце на диску видно в «Системні параметри» → «Загальні» → «Сховище». [Apple](https://support.apple.com/uk-ua/guide/mac-help/syspf9b375b9/mac)
- Якщо MacBook ремонтували, у «Системні параметри» → «Загальні» → «Відомості» може з’явитися розділ «Запчастини та обслуговування». Він є на Mac із чипом Apple з macOS Tahoe 26 або новішою та показує материнську плату, плату Touch ID, а на частині моделей дисплей. [Apple](https://support.apple.com/uk-ua/123123)

## Джерела

- [Як знайти назву моделі й серійний номер комп’ютера Mac](https://support.apple.com/uk-ua/102767)
- [Як визначити модель MacBook Air](https://support.apple.com/uk-ua/102869)
- [Як визначити модель свого MacBook Pro](https://support.apple.com/uk-ua/108052)
- [Як визначити модель MacBook](https://support.apple.com/uk-ua/103257)
- [Як переглянути пристрої, на яких виконано вхід в обліковий запис Apple](https://support.apple.com/uk-ua/102649)
- [Отримання інформації про систему комп’ютера Mac](https://support.apple.com/uk-ua/guide/mac-help/syspr35536/mac)
- [Перегляд задіяного та вільного місця на комп’ютері Mac](https://support.apple.com/uk-ua/guide/mac-help/syspf9b375b9/mac)
- [Історія обслуговування та заміни деталей комп’ютера Mac](https://support.apple.com/uk-ua/123123)
- [checkcoverage.apple.com](https://checkcoverage.apple.com/?locale=uk_UA)
- [Apple Regulatory Information: MacBook Air 13-inch M1 (Model A2337)](https://regulatoryinfo.apple.com/rfexposure/model/A2337/en)
- [Apple Regulatory Information: MacBook Air 13-inch M2 (Model A2681)](https://regulatoryinfo.apple.com/rfexposure/model/A2681/en)
- [Apple Regulatory Information: MacBook Air (13-inch) (Model A1466)](https://regulatoryinfo.apple.com/rfexposure/model/A1466/en)
- [EveryMac.com: де знайти номер моделі Mac](https://everymac.com/mac-identification/how-to-find-apple-model-family-numbers-for-mac-identification.html)

[AppleFun Service](https://service.applefun.com.ua/?utm_source=github&utm_medium=referral&utm_campaign=checklist)
