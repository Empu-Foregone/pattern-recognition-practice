# Практичні роботи з розпізнавання образів
Репозиторій містить результати практичних робіт з дисципліни
«Розпізнавання образів і машинне навчання».
## Автор
- Студент: <Стадницький Павло>
- Група: <ІН-32-2>
- Заклад освіти: <Сумський Державний Університет>
## Структура репозиторію
- `notebooks/` – Google Colab і Jupyter Notebook;
- `data/` – навчальні набори даних;
- `reports/` – звіти та додаткові матеріали;
- `README.md` – опис проєкту;
- `.gitignore` – перелік файлів, які не додаються до Git.
## Практичні роботи

## Практична робота 1
**Тема:** Google Colab, GitHub і перше знайомство з даними.
У роботі використано набір даних Iris. Виконано:
- створення структури ML-проєкту;
- підключення Google Drive;
- завантаження та збереження набору даних;
- дослідження структури таблиці;
- отримання описової статистики;
- побудову розподілів ознак;
- формулювання задачі багатокласової класифікації.

## Практична робота 2
**Тема:** Дослідницький аналіз і підготовка даних.
У роботі виконано:
- створення навчального набору з контрольованими проблемами;
- аналіз пропущених значень;
- пошук і видалення дублікатів;
- виправлення типів даних;
- стандартизацію категорій;
- виявлення аномальних значень;
- заповнення пропусків;
- побудову розподілів і матриці кореляцій;
- one-hot-кодування категоріальної ознаки;
- кодування цільової змінної;
- формування навчальної й тестової вибірок;
- перевірку розподілу класів;
- збереження підготовлених даних.
[Відкрити Notebook](notebooks/PR02_Стадницький_Павло.ipynb)

## Практична робота 3
**Тема:** Перша модель і базове оцінювання якості.
У роботі виконано:
- формування навчальної й тестової вибірок;
- побудову DummyClassifier;
- побудову дерева рішень;
- отримання прогнозів;
- розрахунок accuracy, precision, recall і F1-міри;
- порівняння результатів на train і test;
- побудову матриці помилок;
- аналіз помилкових прогнозів;
- збереження навченої моделі.

### Основні результати

 
  
    

    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead tr th {
        text-align: left;
    }

    .dataframe thead tr:last-of-type th {
        text-align: right;
    }


  
    
      
      accuracy
      f1_macro
    
    
      dataset
      test
      train
      test
      train
    
    
      model
      
      
      
      
    
  
  
    
      DecisionTree
      0.933
      0.983
      0.933
      0.983
    
    
      DummyClassifier
      0.333
      0.339
      0.167
      0.169
    
  


    

  
    

  
    
  
    

  
    .colab-df-container {
      display:flex;
      gap: 12px;
    }

    .colab-df-convert {
      background-color: #E8F0FE;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      fill: #1967D2;
      height: 32px;
      padding: 0 0 0 0;
      width: 32px;
    }

    .colab-df-convert:hover {
      background-color: #E2EBFA;
      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
      fill: #174EA6;
    }

    .colab-df-buttons div {
      margin-bottom: 4px;
    }

    [theme=dark] .colab-df-convert {
      background-color: #3B4455;
      fill: #D2E3FC;
    }

    [theme=dark] .colab-df-convert:hover {
      background-color: #434B5C;
      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
      fill: #FFFFFF;
    }
  

    
      const buttonEl =
        document.querySelector('#df-19c640e9-30b3-4a17-83b8-a70843bd65e3 button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-19c640e9-30b3-4a17-83b8-a70843bd65e3');
        const dataTable =
          await google.colab.kernel.invokeFunction('convertToInteractive',
                                                    [key], {});
        if (!dataTable) return;

        const docLinkHtml = 'Like what you see? Visit the ' +
          '<a target="_blank" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'
          + ' to learn more about interactive tables.';
        element.innerHTML = '';
        dataTable['output_type'] = 'display_data';
        await google.colab.output.renderOutput(dataTable, element);
        const docLink = document.createElement('div');
        docLink.innerHTML = docLinkHtml;
        element.appendChild(docLink);
      }
    
  
[Відкрити Notebook](notebooks/PR03_Стадницький_Павло.ipynb)
    
  
