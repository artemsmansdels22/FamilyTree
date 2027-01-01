# Генеалогическое древо (актуально на 01.01.2027)

Файл отрисовывается автоматически на GitHub с помощью **Mermaid**.
В древо включены только документально подтверждённые и точно выверенные линии (неподтверждённая ветка со схемы `Астафьев.jpg` временно исключена).

```mermaid
flowchart TD
    %% Стили
    classDef latvia fill:#e3f2fd,stroke:#1565c0,stroke-width:1.5px,color:#0d47a1
    classDef siberia fill:#e8f5e9,stroke:#2e7d32,stroke-width:1.5px,color:#1b5e20
    classDef united fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100
    classDef union fill:#ffffff,stroke:#757575,stroke-width:1px,color:#212121

    %% --- ВЕТВЬ 1: ЛАТВИЙСКО-ЛИТОВСКАЯ ---
    subgraph LV ["Ветвь 1: Латвийско-литовская"]
        direction TB
        Donat["Донат Францев Журавский<br/>~1845, Борнская вол."]:::latvia
        Rozalia["Розалия Викентьева<br/>~1852, Борнская вол."]:::latvia
        U_DR(("брак")):::union
        Donat --- U_DR
        Rozalia --- U_DR

        Ludvig["Людвиг Ситник"]:::latvia

        Florian["Флориан Марцинкевич<br/>дворянин, Ново-Алекс. у."]:::latvia
        Yulia["Юлия Марцинкевич"]:::latvia
        U_FY(("брак")):::union
        Florian --- U_FY
        Yulia --- U_FY

        Avgust["Август Фридрихов Рейсель<br/>~1835, Варклянская вол."]:::latvia
        Barbara["Барбара Христ. Рейсель<br/>~1837, Варклянская вол."]:::latvia
        U_AB(("брак")):::union
        Avgust --- U_AB
        Barbara --- U_AB

        %% Поколение II
        Aleksandr["Александр Донатович Журавский<br/>09.04.1893 – 31.12.1974<br/>х. Krastiņi 27 / Краслава"]:::latvia
        Veronika["Вероника Людвиговна Ситник<br/>07.04.1892 – 26.08.1969<br/>с. Каплава"]:::latvia
        U_DR --> Aleksandr
        Ludvig --> Veronika
        U_AV(("брак")):::union
        Aleksandr --- U_AV
        Veronika --- U_AV

        Stanislav["Станислав Флорианович Марцинкевич<br/>1872 – 27.09.1948<br/>Тамбов / с. Каплава"]:::latvia
        Tekla["Текля Августовна Рейсель<br/>1881 – 16.04.1964<br/>с. Каплава"]:::latvia
        U_FY --> Stanislav
        U_AB --> Tekla
        U_ST(("16.02.1903 ст.ст.<br/>Тамбов")):::union
        Stanislav --- U_ST
        Tekla --- U_ST

        %% Поколение III
        Vilhelms1915["Вильгельм Александрович Журавский<br/>01.09.1915 – 11.11.1997<br/>Удришская вол. / Валмиера"]:::latvia
        SibsZ["Братья/сестра:<br/>Аполлония (1918), Виктор (07.05.1920),<br/>Валентин-Зенон (10.10.1924)"]:::latvia
        U_AV --> Vilhelms1915
        U_AV --> SibsZ

        Marija1913["Мария Станиславовна Марцинкевич<br/>25.08.1913 ст.ст. – 27.11.1994<br/>Тамбов / Валмиера"]:::latvia
        SibsM["Братья/сёстры:<br/>Владимир (1903), Лев (18.02.1910 ст.ст.),<br/>Юзефа (~1917), Аполлония (~1919),<br/>Бронислав (~1925)"]:::latvia
        U_ST --> Marija1913
        U_ST --> SibsM

        U_VM(("23.06.1940<br/>Краслава")):::union
        Vilhelms1915 --- U_VM
        Marija1913 --- U_VM

        %% Поколение IV (Латвия)
        Regina["Регина Вильгельмовна Шарова<br/>25.12.1942 – 06.02.2016<br/>Валмиера"]:::latvia
        Viktor1953["Виктор Вильгельмович Журавский<br/>11.06.1953 (Краслава) – 02.11.2020 (Чита)"]:::latvia
        U_VM --> Regina
        U_VM --> Viktor1953
    end

    %% --- ВЕТВЬ 2: ЗАБАЙКАЛЬСКАЯ ---
    subgraph ZAB ["Ветвь 2: Забайкальская"]
        direction TB
        Aleksey["Алексей Шаршин<br/>с. Башурово"]:::siberia
        Fedor["Фёдор Алексеевич Шаршин<br/>~1874, с. Башурово"]:::siberia
        Aleksandra["Александра Шаршина<br/>~1877"]:::siberia
        Aleksey --> Fedor
        U_FA(("брак")):::union
        Fedor --- U_FA
        Aleksandra --- U_FA

        Leonty["Леонтий Фёдорович Шаршин<br/>17.06.1915 (Башурово) – 03.02.1974 (Чита)"]:::siberia
        SibsSh["Братья/сёстры (1923):<br/>Фёкла (~1905), Парасковья (~1910),<br/>Илья (~1911), Николай (~1923)"]:::siberia
        U_FA --> Leonty
        U_FA --> SibsSh

        Ekaterina["Екатерина Васильевна Шаршина<br/>(ур. Астафьева)"]:::siberia

        U_LE(("04.06.1939<br/>Чита")):::union
        Leonty --- U_LE
        Ekaterina --- U_LE

        Vera1950["Вера Леонтьевна Шаршина<br/>14.08.1950, с. Синельга"]:::siberia
        Nadezhda1950["Надежда Леонтьевна Колоколова (ур. Шаршина)<br/>14.08.1950 – 05.12.1998"]:::siberia
        U_LE --> Vera1950
        U_LE --> Nadezhda1950
    end

    %% --- ОБЪЕДИНЁННАЯ ВЕТВЬ (ПОКОЛЕНИЯ V–VI) ---
    U_VV(("13.11.1973 – 1981<br/>Чита")):::union
    Viktor1953 --- U_VV
    Vera1950 --- U_VV

    Vilgelm1975["Вильгельм Викторович Журавский<br/>04.01.1975, г. Чита"]:::united
    U_VV --> Vilgelm1975

    Marina1977["Марина Викторовна Ничипорук<br/>29.04.1977, г. Свободный"]:::united
    U_VM2(("02.06.2001 – 16.11.2004<br/>Москва")):::union
    Vilgelm1975 --- U_VM2
    Marina1977 --- U_VM2

    Anna2002["Анна Вильгельмовна Журавская<br/>31.12.2002, г. Москва"]:::united
    U_VM2 --> Anna2002

    Tatyana1977["Татьяна Николаевна Серова<br/>03.01.1977"]:::united
    U_VT(("союз")):::union
    Vilgelm1975 --- U_VT
    Tatyana1977 --- U_VT

    Artem2007["Артём Вильгельмович Серов<br/>25.12.2007, г. Москва"]:::united
    U_VT --> Artem2007
```
