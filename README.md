README.md

# Currency Converter - Конвертер валют

## Информация об авторе
**Имя и фамилия:** Азалия Музафарова  
**Дата создания:** Май 2026

## Описание программы

**Currency Converter** - это GUI-приложение для конвертации валют с использованием актуальных курсов из внешнего API. Приложение позволяет конвертировать суммы между различными валютами, просматривать историю конвертаций, сохранять и загружать данные в формате JSON.

### Возможности:
- ✅ Конвертация валют по актуальному курсу (24 валюты)
- ✅ Выбор валюты "из" и валюты "в"
- ✅ Кнопка обмена валют местами (⇄)
- ✅ Отображение текущего курса конвертации
- ✅ Сохранение истории конвертаций в JSON-файл
- ✅ Загрузка истории из JSON-файла при запуске
- ✅ Таблица истории с датой, суммой и курсом
- ✅ Очистка всей истории конвертаций
- ✅ Валидация вводимых данных (положительное число)
- ✅ Кнопка обновления актуального курса

## Инструкция по запуску

### Требования:
- Python 3.6 или выше
- Установленная библиотека `requests`

### Установка зависимостей:
```bash
pip install requests
```

### Запуск:
1. Откройте терминал или командную строку
2. Перейдите в директорию проекта:
   ```bash
   cd currency-converter
   ```
3. Запустите приложение:
   ```bash
   python currency_converter.py
   ```

## 🔑 Получение API-ключа

Для работы приложения необходим бесплатный API-ключ:

1. Перейдите на [Exchangerate-api.com](https://app.exchangerate-api.com/sign-up)
2. Зарегистрируйтесь (бесплатный тариф: 1500 запросов/месяц)
3. Подтвердите email
4. Скопируйте API-ключ из личного кабинета
5. В коде замените значение переменной `API_KEY` на ваш ключ:
   ```python
   API_KEY = "ваш_ключ"
   ```

## Примеры использования

### Конвертация валют:
1. Выберите **валюту "Из"** (например, "USD")
2. Выберите **валюту "В"** (например, "EUR")
3. Введите **сумму** (например, 100)
4. Нажмите кнопку **"КОНВЕРТИРОВАТЬ"** или нажмите Enter
5. Результат отобразится в поле ниже:
   - `100.00 USD = 92.50 EUR`

### Обмен валют местами:
- Нажмите кнопку **"⇄"** между выпадающими списками
- Валюты "Из" и "В" поменяются местами

### Обновление курса:
- Нажмите кнопку **"🔄 Обновить курс"** в нижней панели
- Текущий курс обновится

### Просмотр истории:
- Все успешные конвертации автоматически сохраняются в таблицу истории
- В таблице отображаются:
  - Дата и время конвертации
  - Исходная сумма и валюта
  - Полученная сумма и валюта
  - Курс конвертации

### Очистка истории:
- Нажмите кнопку **"🗑️ Очистить историю"**
- Подтвердите действие
- Вся история будет удалена

### Тестовые данные (примеры для проверки):

Попробуйте выполнить следующие конвертации для тестирования:

| Исходная сумма | Из валюты | В валюту | Ожидаемый результат |
|----------------|-----------|----------|---------------------|
| 100 | USD | EUR | ~92-94 EUR |
| 5000 | RUB | USD | ~54-56 USD |
| 1000 | JPY | CNY | ~48-52 CNY |
| 50 | GBP | EUR | ~58-60 EUR |
| 10000 | KRW | USD | ~7-8 USD |

**Для проверки валидации:**
| Действие | Ожидаемый результат |
|----------|---------------------|
| Ввод: -50 | Ошибка: "Сумма должна быть положительным числом" |
| Ввод: "abc" | Ошибка: "не является числом" |
| Пустое поле | Ошибка: "Введите сумму для конвертации" |
| Одинаковые валюты | Результат = введённой сумме (курс = 1.0) |

## Валидация данных

Приложение проверяет:
- Сумма не должна быть пустой
- Сумма должна быть положительным числом
- Сумма должна быть корректным числовым значением
- При проблемах с сетью выводится сообщение об ошибке
- При ошибке API выводится понятное сообщение

## Сохранение данных

- Все конвертации автоматически сохраняются в файл `conversion_history.json`
- При запуске приложения история загружается из файла
- Файл создаётся автоматически при первой конвертации
- История ограничена 50 последними записями

### Пример содержимого `conversion_history.json`:
```json
[
  {
    "date": "2026-05-06 14:30:25",
    "from_amount": 100,
    "from_curr": "USD",
    "to_amount": 92.5,
    "to_curr": "EUR",
    "rate": 0.925
  }
]
```

## Структура проекта

```
currency-converter/
├── currency_converter.py    # Основной файл приложения
├── README.md                # Документация проекта
├── .gitignore               # Файл игнорирования для Git
├── .git/                    # Git репозиторий
└── conversion_history.json  # Файл истории (создаётся автоматически)
```

**Примечание:** Файл `conversion_history.json` **не включён** в репозиторий, так как он создаётся автоматически при работе программы и содержит пользовательские данные.

## Поддерживаемые валюты

| Код | Валюта |
|-----|--------|
| USD | Доллар США |
| EUR | Евро |
| RUB | Российский рубль |
| GBP | Британский фунт |
| CNY | Китайский юань |
| JPY | Японская иена |
| CAD | Канадский доллар |
| CHF | Швейцарский франк |
| AUD | Австралийский доллар |
| NZD | Новозеландский доллар |
| TRY | Турецкая лира |
| INR | Индийская рупия |
| BRL | Бразильский реал |
| MXN | Мексиканское песо |
| SGD | Сингапурский доллар |
| KRW | Южнокорейская вона |
| UAH | Украинская гривна |
| KZT | Казахстанский тенге |
| PLN | Польский злотый |
| SEK | Шведская крона |
| NOK | Норвежская крона |
| DKK | Датская крона |
| HKD | Гонконгский доллар |
| ZAR | Южноафриканский рэнд |

## Используемые технологии

- **Python 3** - язык программирования
- **Tkinter** - стандартная GUI-библиотека Python
- **Requests** - библиотека для HTTP-запросов к API
- **JSON** - формат хранения истории
- **Git** - система контроля версий
- **Exchangerate-api.com** - внешний API для получения курсов валют

## История коммитов

1. ✅ Создание базового интерфейса (выбор валют, поле ввода, кнопка)
2. ✅ Интеграция с внешним API для получения курсов
3. ✅ Реализация функции конвертации
4. ✅ Добавление таблицы истории конвертаций
5. ✅ Сохранение и загрузка истории в JSON
6. ✅ Добавление валидации вводимых данных
7. ✅ Реализация кнопки обмена валют местами
8. ✅ Создание документации README.md
9. ✅ Публикация на GitHub

from tkinter import *
from tkinter import ttk, messagebox
import json
import requests
from datetime import datetime

# ============ КОНФИГУРАЦИЯ ============
API_KEY = "f2a065278642b621c09cc644"  #   мой ключ
BASE_URL = "https://v6.exchangerate-api.com/v6"

# Список валют
CURRENCIES = [
    "USD", "EUR", "RUB", "GBP", "CNY", "JPY", "CAD", "CHF",
    "AUD", "NZD", "TRY", "INR", "BRL", "MXN", "SGD", "KRW",
    "UAH", "KZT", "PLN", "SEK", "NOK", "DKK", "HKD", "ZAR"
]

# ============ ГЛОБАЛЬНЫЕ ПЕРЕМЕННЫЕ ============
history = []  # Список для хранения истории конвертаций
HISTORY_FILE = "conversion_history.json"  # Файл для сохранения истории


# ============ ФУНКЦИИ РАБОТЫ С ФАЙЛАМИ ============
def load_history():
    """Загружает историю из JSON-файла"""
    global history
    try:
        with open(HISTORY_FILE, "r", encoding='utf-8') as file:
            history = json.load(file)
            update_history_table()
    except FileNotFoundError:
        history = []


def save_history():
    """Сохраняет историю в JSON-файл"""
    try:
        with open(HISTORY_FILE, "w", encoding='utf-8') as file:
            json.dump(history, file, ensure_ascii=False, indent=2)
    except Exception as e:
        print(f"Ошибка сохранения: {e}")


# ============ ФУНКЦИИ КОНВЕРТАЦИИ ============
def get_exchange_rate(from_curr, to_curr):
    """Получает курс валют через API"""
    try:
        url = f"{BASE_URL}/{API_KEY}/pair/{from_curr}/{to_curr}"
        response = requests.get(url, timeout=10)
        
        if response.status_code == 200:
            data = response.json()
            if data.get("result") == "success":
                return data["conversion_rate"]
            else:
                messagebox.showerror("Ошибка", f"Ошибка API: {data.get('error-type', 'Неизвестная ошибка')}")
                return None
        else:
            messagebox.showerror("Ошибка", f"HTTP ошибка: {response.status_code}")
            return None
            
    except requests.exceptions.ConnectionError:
        messagebox.showerror("Ошибка сети", "Нет подключения к интернету")
        return None
    except requests.exceptions.Timeout:
        messagebox.showerror("Ошибка", "Превышено время ожидания")
        return None
    except Exception as e:
        messagebox.showerror("Ошибка", f"Произошла ошибка: {e}")
        return None


def convert():
    """Выполняет конвертацию валюты"""
    # Получаем значения из полей
    amount_str = amount_entry.get().strip()
    from_curr = from_currency.get()
    to_curr = to_currency.get()
    
    # Проверка суммы
    if not amount_str:
        messagebox.showwarning("Предупреждение", "Введите сумму для конвертации")
        return
    
    try:
        amount = float(amount_str)
        if amount <= 0:
            messagebox.showwarning("Предупреждение", "Сумма должна быть положительным числом")
            amount_entry.delete(0, END)
            return
    except ValueError:
        messagebox.showwarning("Предупреждение", f"'{amount_str}' - не является числом")
        amount_entry.delete(0, END)
        return
    
    # Если валюты одинаковые
    if from_curr == to_curr:
        result = amount
        rate = 1.0
        result_label.config(text=f"{amount:,.2f} {from_curr} = {result:,.2f} {to_curr}")
        
        # Сохраняем в историю
        save_to_history(amount, from_curr, result, to_curr, rate)
        return
    
    # Получаем курс через API
    rate = get_exchange_rate(from_curr, to_curr)
    
    if rate is not None:
        result = amount * rate
        
        # Обновляем отображение результата
        result_label.config(
            text=f"{amount:,.2f} {from_curr} = {result:,.2f} {to_curr}"
        )
        rate_label.config(text=f"1 {from_curr} = {rate:.4f} {to_curr}")
        
        # Сохраняем в историю
        save_to_history(amount, from_curr, result, to_curr, rate)


def save_to_history(amount, from_curr, result, to_curr, rate):
    """Сохраняет конвертацию в историю"""
    record = {
        "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "from_amount": round(amount, 2),
        "from_curr": from_curr,
        "to_amount": round(result, 2),
        "to_curr": to_curr,
        "rate": round(rate, 4)
    }
    
    history.insert(0, record)  # Добавляем в начало (последние сверху)
    
    # Ограничиваем историю 50 записями
    if len(history) > 50:
        history.pop()
    
    save_history()
    update_history_table()


def update_history_table():
    """Обновляет таблицу истории"""
    # Очищаем таблицу
    for item in history_table.get_children():
        history_table.delete(item)
    
    # Заполняем таблицу записями из истории
    for record in history:
        history_table.insert("", "end", values=(
            record["date"],
            f"{record['from_amount']:,.2f}",
            record["from_curr"],
            f"{record['to_amount']:,.2f}",
            record["to_curr"],
            f"{record['rate']:.4f}"
        ))


def clear_history():
    """Очищает всю историю"""
    if messagebox.askyesno("Подтверждение", "Вы уверены, что хотите очистить всю историю?"):
        global history
        history = []
        save_history()
        update_history_table()
        messagebox.showinfo("Успех", "История очищена")


def update_rate():
    """Обновляет текущий курс валют"""
    from_curr = from_currency.get()
    to_curr = to_currency.get()
    
    if from_curr == to_curr:
        rate_label.config(text="")
        return
    
    rate = get_exchange_rate(from_curr, to_curr)
    if rate is not None:
        rate_label.config(text=f"1 {from_curr} = {rate:.4f} {to_curr}")


def swap_currencies():
    """Меняет местами валюты (из и в)"""
    from_val = from_currency.get()
    to_val = to_currency.get()
    from_currency.set(to_val)
    to_currency.set(from_val)
    update_rate()


# ============ СОЗДАНИЕ ГЛАВНОГО ОКНА ============
window = Tk()
window.title("💱 Конвертер валют")
window.geometry("900x650")
window.configure(bg="#f0f0f0")


# ============ ЗАГОЛОВОК ============
Label(
    text="CONVERTER", 
    font="Arial 24 bold", 
    bg="#f0f0f0", 
    fg="#2c3e50"
).pack(pady=10)

Label(
    text="Конвертер валют", 
    font="Arial 14", 
    bg="#f0f0f0", 
    fg="#7f8c8d"
).pack(pady=5)


# ============ ВЕРХНЯЯ ПАНЕЛЬ (КОНВЕРТАЦИЯ) ============
converter_frame = Frame(window, bg="white", relief=RAISED, bd=2)
converter_frame.pack(pady=20, padx=20, fill=X)

# Поле ввода суммы
Label(converter_frame, text="Сумма:", font="Arial 12", bg="white").grid(row=0, column=0, padx=10, pady=10, sticky=W)
amount_entry = Entry(converter_frame, font="Arial 14", width=15)
amount_entry.grid(row=0, column=1, padx=10, pady=10)

# Из валюты
Label(converter_frame, text="Из валюты:", font="Arial 12", bg="white").grid(row=1, column=0, padx=10, pady=5, sticky=W)
from_currency = ttk.Combobox(converter_frame, values=CURRENCIES, font="Arial 12", width=10, state="readonly")
from_currency.set("USD")
from_currency.grid(row=1, column=1, padx=10, pady=5)

# Кнопка обмена валют
swap_btn = Button(
    converter_frame, 
    text="⇄", 
    font="Arial 14 bold",
    bg="#3498db", 
    fg="white",
    cursor="hand2",
    command=swap_currencies
)
swap_btn.grid(row=1, column=2, padx=5, pady=5)

# В валюту
Label(converter_frame, text="В валюту:", font="Arial 12", bg="white").grid(row=1, column=3, padx=10, pady=5, sticky=W)
to_currency = ttk.Combobox(converter_frame, values=CURRENCIES, font="Arial 12", width=10, state="readonly")
to_currency.set("EUR")
to_currency.grid(row=1, column=4, padx=10, pady=5)

# Кнопка конвертации
convert_btn = Button(
    converter_frame,
    text="🔄 КОНВЕРТИРОВАТЬ",
    font="Arial 12 bold",
    bg="#27ae60",
    fg="white",
    cursor="hand2",
    command=convert
)
convert_btn.grid(row=2, column=0, columnspan=5, pady=15)

# Текущий курс
rate_label = Label(converter_frame, text="", font="Arial 10", bg="white", fg="#7f8c8d")
rate_label.grid(row=3, column=0, columnspan=5, pady=5)

# Результат
result_label = Label(
    converter_frame, 
    text="", 
    font="Arial 18 bold", 
    bg="white", 
    fg="#2c3e50"
)
result_label.grid(row=4, column=0, columnspan=5, pady=15)


# ============ НИЖНЯЯ ПАНЕЛЬ (ИСТОРИЯ) ============
history_frame = Frame(window, bg="white", relief=RAISED, bd=2)
history_frame.pack(pady=10, padx=20, fill=BOTH, expand=True)

Label(
    history_frame, 
    text="📜 ИСТОРИЯ КОНВЕРТАЦИЙ", 
    font="Arial 12 bold", 
    bg="white"
).pack(pady=10)

# Таблица истории (Treeview)
columns = ("date", "from_amount", "from_curr", "to_amount", "to_curr", "rate")
history_table = ttk.Treeview(
    history_frame,
    columns=columns,
    show="headings",
    height=10
)

# Настройка колонок
history_table.heading("date", text="Дата")
history_table.heading("from_amount", text="Сумма")
history_table.heading("from_curr", text="Из")
history_table.heading("to_amount", text="Получено")
history_table.heading("to_curr", text="В")
history_table.heading("rate", text="Курс")

history_table.column("date", width=130)
history_table.column("from_amount", width=80)
history_table.column("from_curr", width=60)
history_table.column("to_amount", width=100)
history_table.column("to_curr", width=60)
history_table.column("rate", width=100)

# Скроллбар
scrollbar = Scrollbar(history_frame, orient=VERTICAL, command=history_table.yview)
history_table.configure(yscrollcommand=scrollbar.set)

history_table.pack(side=LEFT, fill=BOTH, expand=True, padx=(10, 0), pady=10)
scrollbar.pack(side=RIGHT, fill=Y, padx=(0, 10), pady=10)

# Кнопка очистки истории
clear_btn = Button(
    history_frame,
    text="🗑️ Очистить историю",
    font="Arial 10",
    bg="#e74c3c",
    fg="white",
    cursor="hand2",
    command=clear_history
)
clear_btn.pack(pady=10)

# Кнопка обновления курса
refresh_btn = Button(
    history_frame,
    text="🔄 Обновить курс",
    font="Arial 10",
    bg="#f39c12",
    fg="white",
    cursor="hand2",
    command=update_rate
)
refresh_btn.pack(pady=5)

# ============ ЗАГРУЗКА ДАННЫХ И ЗАПУСК ============
load_history()
update_rate()

window.mainloop()

