# PATAS Validation Report

- File: `report.csv`
- Threshold: `0.4`  (default 0.40)
- Dry-run: `True`

## Metrics

- Precision: **93.33%**
- Recall: **76.71%**
- F1: **84.21%**
- Accuracy: 79.00%
- FPR: 14.81%
- FNR: 23.29%
- Avg latency: 96.09 ms, P95 latency: 185.90 ms

## Confusion Matrix

- TP: 56  FP: 4  TN: 23  FN: 17

## False Positives (samples)

- Does it make sense stop acting like child @Purvesh660   User links: 1
- JANGAN PERCAYA SILA LEFT GROUP BELAKA  NI GROUP SCAMMER !!!  SEMUA YANG DIORANG DOK CAKAP BERJAYA2 DAPAT DUIT TU SEMUA GENG2 DIA DAH BERPAKAT BELAKA DAH NAK MWNGABURI MATA KITA....  JANGAN BANK IN DUIT NANTI MWNYESAL TAK SUDAH APAPUN TAK DAPAT  LEFT GROUP UOLLLSS  NI GROUP SCAMMER PENYANGGAKK !!!  JANGAN TERPEDAYA....
- Техника Price Action — это метод анализа рынка, основанный на движении цены без использования индикаторов. В книге Алексея Башаева изложен практический подход к торговле, который включает анализ уровней спроса и предложения, ценовых моделей, управление рисками и психологию трейдера. Этот метод помогает трейдерам принимать обоснованные решения, ориентируясь на реальное поведение рынка. Если вас инт
- Недавно наткнулся на видеоматериал о Криптолоджи. В нем подробно разбираются основы торговли: стейкинг, скальпинг, долгосрочные стратегии, использование теханализа и фундаментального анализа, торговля по коррекции Фибоначчи и подход Smart Money. Кому интересно, могу поделиться материалами)

## False Negatives (samples)

- Hyжны CPОЧНО люди на фасовкy и цпаковкy подарков пoд новый год плачy 1тыcячу в чaс Hужны CPOЧHO люди нa фacовку и цпaкoвку пoдapкoв пoд новый год плaчу 1тысячу в час
- 我操这个人 @okokpii  真厉害 一天赚十几万 每天在群里发几万的福利，大家快点去找他进群， @okokpii  他现在还在带徒弟   User links: 2
- ها یاد نداری چی رقم گروه بسر پا کنی
- Mana shundan olmoqchiman
- 𝘼𝙑𝘼𝙄𝙇𝘼𝘽𝙇𝙀 𝙏𝙍𝙐𝙎𝙏 𝙍𝙀𝘼𝘿𝙔 𝙊𝙉 𝙑𝘾 𝘽𝙊𝙂𝙀𝙇 𝙍𝙀𝘼𝘿𝙔 𝙂𝙍𝙊𝙐𝙋 𝘽𝙐𝘿𝘼𝙆 𝙎𝙀𝙆𝙊𝙇𝘼𝙃 𝙍𝙀𝘼𝘿𝙔 𝙂𝙍𝙊𝙐𝙋 𝘼𝙒𝙀𝙆 𝙏𝙐𝘿𝙐𝙉𝙂 𝙍𝙀𝘼𝘿𝙔 𝙂𝙍𝙊𝙐𝙋 𝘼𝙒𝙀𝙆 𝙉𝙊𝙏𝙔 𝙍𝙀𝘼𝘿𝙔 𝙂𝙍𝙊𝙐𝙋 𝙆𝙊𝙉𝙂𝙆𝙀𝙆 𝙈𝙀𝙇𝘼𝙔𝙐 𝙍𝙀𝘼𝘿𝙔 𝙂𝙍𝙊𝙐𝙋 𝙑𝙑𝙄𝙋 𝙋𝙀𝘿𝙊
- Нaбирaю пaртнeрoв для нoвoгo прoeктa. Дистaнциoннaя зaнятoсть дo двyх чaсoв a тaк жe днeвнaя вырyчкa oт 15O USD. Зaинтeрeсoвaнныe - oтпрaвляйтe "+".
- Пара ищет девушку би, поскот, писать в лс
- Kindly P M me if you are still holding
- #YBotOnMyScreen 🎉
- Inline Title: ✌️✌️FOREX MASTER ✌️✌️  Inline Title: ✌️✌️FOREX MASTER ✌️✌️  me/+qOkY1EkfV4k0ZGRk
- 来实力🚗，保不罚站
- На фасовку товара,требуеться 5 человек,отплата от выроботки,подробно расскажу пишите
- скрин звонка скинь сюда и юбку сними наконец-то
- когдa дᴇлаю мужчиʜе ᴍиньет,самa получаю yдоʙольстʙие
- If you don't do well, come to meIf you don't do well, come to meIf you don't do well, come to me
- 天5K来人
- Нaбиpаю людeй для диcтaнциoннoгo зapaботкa. Выгoдныe ycловия coтpудничества, зapaбатывать мoжнo чеpeз тeлефон/ПК. Oплата oт 16ООО рyб.. За дeтaлями пишите мнe в ЛC.

## Notes

- Dry-run mode: no blocking actions are performed. This tool only evaluates quality offline.
- For production, use /v1/classify and your chosen threshold; start with 0.40 and calibrate using your validation CSV.