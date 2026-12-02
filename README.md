# П07-2. Добавление функций CI
Создать репозиторий под новый проект
1. В своём профиле на гитлабе создать новый репо
2. Склонировать этот репо к себе на vm командой  
git clone
4. Перенести в новый каталог с репо все файлы лабы (плейбуки,
роли, и т.д.)  
Добавить функции CI  
6. Активировать Actions на стороне github  
7. Создать и протестировать CI-пайплайны  


# Создать репозиторий под новый проект  
1. В своём профиле на гитлабе создать новый реп  
2. Склонировать этот репо к себе на vm командой git clone  
3. Перенести в новый каталог с репо все файлы лабы (плейбуки, роли, и т.д.)  
<img width="718" height="721" alt="Снимок4" src="https://github.com/user-attachments/assets/e0ad6ff1-a27d-4f8c-8c18-1249c6b92bc5" />

5. Активируем CI-пайплайны (сценарии)– Github Actions  
<img width="856" height="510" alt="Снимок" src="https://github.com/user-attachments/assets/8faa9f25-fbd8-4ed4-b8f8-e8af2227c5d3" />

7. Добавляем CI-пайплайны (сценарии)– Github Actions  
<img width="741" height="107" alt="Снимок5" src="https://github.com/user-attachments/assets/2e826171-a8cf-42fd-932d-83d7d225fc0e" />

9. Тестовый сценарий–посмотреть как работает runner на стороне GitHub  
<img width="730" height="344" alt="Снимок6" src="https://github.com/user-attachments/assets/075e7f36-2c16-4460-9925-f8c7ec4deacf" />  

11. Добавьтесценарии CI в гит  
<img width="806" height="644" alt="Снимок1" src="https://github.com/user-attachments/assets/07c7f51d-50ca-4739-8534-08151f23e768" />

   
Боевой сценарий– линтер .github/workflows/lint.yml  
<img width="546" height="319" alt="Снимок8" src="https://github.com/user-attachments/assets/48d09f46-95bd-4031-a538-ace115651774" />
<img width="728" height="342" alt="Снимок9" src="https://github.com/user-attachments/assets/b48d37e0-9d2f-4d64-ba56-b728cfdfc5f8" />

Добавляем новый сценарий в гит  
Проверяем, как отрабатывает сценарий  
<img width="865" height="626" alt="Снимок3" src="https://github.com/user-attachments/assets/143e6819-5d3c-4bdb-ac0d-adcc85a87b80" />


У тим-лида в гитхабе в мердж-реквесте будут отображаться статусы прохождения пайплайнов  
<img width="484" height="326" alt="Снимок12" src="https://github.com/user-attachments/assets/b5aef686-c399-4616-af53-20b8804b25b6" />
