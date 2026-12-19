--- 
hide:
  - footer
comments: true
---
# برنامه نویسی پویا (Dynamic Programming)

## توضیحات 
در برنامه‌نویسی پویا (Dynamic Programming یا به اختصار دی‌پی) حل مسئله را به چند سوال کوچک‌تر می‌شکنیم. هر سوال را یک **حالت** (State) می‌نامیم. برای هر حالت باید بدانیم چه اطلاعاتی برای مشخص کردن آن کافی است و جوابش را از روی کدام حالت‌ها می‌توان ساخت. به این ارتباط **انتقال** می‌گوییم.

### چه زمانی از دی‌پی استفاده می‌کنیم؟

فرض کنید از خانه‌ی صفر شروع می‌کنیم و هر بار یک یا دو خانه جلو می‌رویم. برای رسیدن به خانه‌ی $5$ آخرین قدم را یا از خانه‌ی $4$ برداشته‌ایم یا از خانه‌ی $3$. لازم نیست همه‌ی مسیرها را بنویسیم؛ اگر تعداد راه‌های رسیدن به این دو خانه را بدانیم، جمعشان جواب ماست. خانه‌های کوچک‌تر را زودتر حساب می‌کنیم تا وقتی به آن‌ها نیاز داریم، جوابشان آماده باشد.

+ در **شمارش**، راه‌ها را به دسته‌های جدا تقسیم می‌کنیم و تعدادشان را جمع می‌زنیم.
+ در مسئله‌ی **امکان‌پذیری**، کافی است دست‌کم یکی از راه‌های رسیدن به حالت فعلی ممکن باشد.
+ در **بهینه‌سازی**، اگر بتوانیم جواب بهینه را از جواب‌های بهینه‌ی حالت‌های کوچک‌تر بسازیم، می‌گوییم مسئله زیرساختار بهینه دارد. مثلا برای کمترین هزینه، هزینه‌ی هر قدم را به بهترین هزینه‌ی رسیدن به خانه‌ی قبلی اضافه می‌کنیم و کمینه می‌گیریم.

!!! tip "آیا دی‌پی همان ذخیره کردن جواب‌های بازگشتی است؟"
    خیر. اگر در بازگشت چند بار به یک حالت برسیم، [ذخیره‌ی جواب‌ها](/Level1/recursive/) جلوی محاسبه‌ی تکراری را می‌گیرد. اما می‌توانیم همان حالت‌ها را از ابتدا به ترتیب مناسب در یک حلقه هم حساب کنیم. در هر دو روش، تعریف حالت و رابطه‌ی بین حالت‌ها یکی است.

### مسئله‌ی فیبوناچی

در [بخش توابع بازگشتی](/Level1/recursive/) دیدیم که می‌توان فیبوناچی را مستقیما از روی تعریفش پیاده کرد.

در این درس از قرارداد $F_0=0$ و $F_1=1$ استفاده می‌کنیم؛ بنابراین مثل درس بازگشت $F_2=1$ است. برای جواب دقیق در همه‌ی کدهای فیبوناچی زیر $0\leq n\leq92$ فرض شده است.

```cpp linenums="1"

long long fib(int n) {
    if (n <= 1)
        return n;
    return fib(n - 1) + fib(n - 2);
}
```

این کد ساده و طبیعی است اما مشکل بزرگی دارد. برای محاسبه‌ی `#!cpp fib(6)` درخت فراخوانی تقریبا به شکل زیر است:

![درخت فراخوانی fib(6)](../assets/images/level2/dp_fib_call_tree.svg){ .figure width="600" }

مقدار `#!cpp fib(4)` دو بار، `#!cpp fib(3)` سه بار و مقادیر کوچک‌تر حتی بیشتر محاسبه می‌شوند، در حالی که جوابشان همیشه یکسان است. این دقیقا همان زیرمسئله‌های تکراری است و باعث می‌شود تعداد فراخوانی‌ها از $\Theta(F_n)$ یعنی نمایی شود؛ مثلا `#!cpp fib(50)` بیش از $40$ میلیارد فراخوانی لازم دارد و خود $F_{50}$ هم در `#!cpp int` جا نمی‌شود.

مشکل این نیست که از بازگشت استفاده کرده‌ایم؛ مشکل این است که جواب یک زیرمسئله بارها حساب می‌شود. دو راه برای رفع آن داریم.

#### روش اول: ذخیره‌ی جواب‌ها

ساده‌ترین راه این است که بعد از اولین محاسبه‌ی هر زیرمسئله، جواب را ذخیره کنیم و دفعات بعد همان را برگردانیم. به این کار ذخیره‌ی جواب‌ها (Memoization) می‌گویند. آرایه‌ای مانند `#!cpp dp` می‌سازیم که همه‌ی خانه‌هایش در ابتدا $-1$ است؛ اولین باری که `#!cpp fib(n)` حساب شد، جواب را در `#!cpp dp[n]` می‌گذاریم.

```cpp linenums="1"

const int MAXN = 92 + 5;

long long dp[MAXN];

long long fib(int n) {
    if (n <= 1)
        return n;
    if (dp[n] != -1) // (1)!
        return dp[n];
    return dp[n] = fib(n - 1) + fib(n - 2);
}

int main() {
    memset(dp, -1, sizeof(dp));
    cout << fib(40) << endl;
}
```

1. اگر این زیرمسئله قبلا حل شده باشد، بدون محاسبه جواب ذخیره‌شده را برمی‌گردانیم.

هر `#!cpp fib(i)` حداکثر یک بار واقعا محاسبه می‌شود، پس زمان از نمایی به $O(n)$ می‌رسد و حافظه هم (آرایه‌ی `#!cpp dp` و پشته‌ی بازگشت) $O(n)$ است. به این روش بالا به پایین (Top-Down) هم می‌گویند، چون از مسئله‌ی اصلی شروع می‌کنیم و به سمت زیرمسئله‌های کوچک‌تر می‌رویم.

#### روش دوم: پر کردن جدول

روش دیگر که در مسابقات بیشتر استفاده می‌شود این است که از کوچک‌ترین حالت‌ها شروع کنیم و کم‌کم جواب حالت‌های بزرگ‌تر را بسازیم. به این روش پایین به بالا (Bottom-Up) یا جدولی (Tabulation) می‌گویند. در فیبوناچی چون $F_0$ و $F_1$ را می‌دانیم، کافی است از روی آن‌ها $F_2$، بعد $F_3$ و همین‌طور تا $F_n$ را حساب کنیم.

```cpp linenums="1"

long long fib(int n) {
    if (n <= 1)
        return n; // (1)!
    vector<long long> dp(n + 1);
    dp[0] = 0;
    dp[1] = 1;
    for (int i = 2; i <= n; i++)
        dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}
```

1. بدون این خط، برای $n = 0$ آرایه فقط یک خانه دارد و نوشتن در `#!cpp dp[1]` خارج از آرایه است.

باز هم هر حالت دقیقا یک بار محاسبه می‌شود و زمان و حافظه $O(n)$ است، با این تفاوت که دیگر خبری از فراخوانی بازگشتی نیست و همه چیز در یک حلقه انجام می‌شود.

!!! warning ""
    اعداد فیبوناچی خیلی سریع بزرگ می‌شوند: $F_{47}$ دیگر در `#!cpp int` جا نمی‌شود و $F_{93}$ در `#!cpp long long`. در سوالات واقعی معمولا جواب را به پیمانه‌ی عددی مانند $10^9 + 7$ می‌خواهند و باید بعد از هر جمع باقی‌مانده بگیرید.

!!! tip "کدام روش بهتر است؟"
    از نظر پیچیدگی زمانی معمولا فرقی ندارند. روش جدولی هزینه‌ی فراخوانی بازگشتی ندارد و کنترل بیشتری روی ترتیب محاسبه و بهینه‌سازی حافظه می‌دهد؛ در عوض در بعضی مسائل نوشتن نسخه‌ی بازگشتی با ذخیره‌ی جواب‌ها ساده‌تر و طبیعی‌تر است (و فقط حالت‌هایی که واقعا لازم‌اند حساب می‌شوند). انتخاب به ساختار مسئله بستگی دارد.

### مراحل حل یک مسئله‌ی دی‌پی

بیشتر مسائل دی‌پی با وجود تفاوت ظاهری، روند حل یکسانی دارند. به جای حفظ کردن فرمول هر مسئله، این چهار قدم را یاد بگیرید:

#### قدم اول: تعریف حالت

مهم‌ترین قدم، تعریف حالت (State) است: هر خانه‌ی آرایه‌ی `#!cpp dp` دقیقا چه چیزی را نگه می‌دارد؟ مثلا «`#!cpp dp[i]` جمله‌ی $i$ام فیبوناچی است»، «`#!cpp dp[i]` کمترین هزینه‌ی رسیدن به خانه‌ی $i$ است» یا «`#!cpp dp[i][j]` تعداد راه‌های رسیدن به خانه‌ی $(i, j)$ است». تا وقتی نتوانید این جمله را دقیق بیان کنید، سراغ کد نروید.

#### قدم دوم: رابطه‌ی انتقال

بعد از تعریف حالت باید مشخص کنیم جواب هر حالت از روی کدام حالت‌های کوچک‌تر به دست می‌آید. به این رابطه، رابطه‌ی انتقال (Transition) می‌گویند و معمولا سخت‌ترین قسمت حل است. مثلا:

$$dp[i] = dp[i-1] + dp[i-2], \qquad dp[i] = \max(dp[i-1],\ dp[i-2] + a_i), \qquad dp[i][j] = dp[i-1][j] + dp[i][j-1]$$

#### قدم سوم: حالت‌های پایه

رابطه‌ی انتقال همیشه به حالت‌های کوچک‌تر وابسته است، پس باید چند حالت اولیه را مستقیم مقداردهی کنیم تا محاسبات از آن‌ها شروع شود. در فیبوناچی $dp[0] = 0$ و $dp[1] = 1$ پایه هستند. اگر پایه اشتباه باشد، کل جدول اشتباه می‌شود.

#### قدم چهارم: ترتیب محاسبه

در روش جدولی باید حالت‌ها را طوری پیمایش کنیم که هنگام محاسبه‌ی هر حالت، همه‌ی حالت‌هایی که به آن‌ها نیاز دارد قبلا پر شده باشند. در فیبوناچی یعنی از کوچک به بزرگ؛ در مسائل دوبعدی ممکن است سطر به سطر یا به ترتیب دیگری باشد.

!!! danger "چهار سوال طلایی"
    تقریبا همه‌ی مسائل دی‌پی با پاسخ به این چهار سوال حل می‌شوند:

    1. هر خانه‌ی `#!cpp dp` چه معنایی دارد؟
    2. هر حالت از روی کدام حالت‌ها ساخته می‌شود؟
    3. حالت‌های پایه کدام‌اند؟
    4. جدول را با چه ترتیبی پر کنیم؟

### بهینه‌سازی حافظه

در بسیاری از مسائل، هر حالت فقط به چند حالت قبلی وابسته است و لازم نیست کل جدول را نگه داریم. در فیبوناچی هر مقدار فقط به دو مقدار قبلی نیاز دارد:

```cpp linenums="1"

long long fib(int n) {
    if (n <= 1)
        return n;
    long long a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        long long c = a + b;
        a = b;
        b = c;
    }
    return b;
}
```

زمان همچنان $O(n)$ است ولی حافظه از $O(n)$ به $O(1)$ رسیده است. بعد از طراحی هر راه حل دی‌پی، بررسی کنید که آیا واقعا به کل جدول نیاز دارید یا چند حالت آخر کافی است (نمونه‌ی دیگری از این کار را در [کوله‌پشتی](/Level2/knapsack/) می‌بینید).

### دی‌پی یک‌بعدی

وقتی حالت مسئله فقط با یک عدد (شماره‌ی خانه، شماره‌ی روز، طول یک رشته و…) مشخص می‌شود، جواب‌ها را در یک آرایه‌ی یک‌بعدی نگه می‌داریم.

#### مسئله

می‌خواهیم از خانه‌ی $0$ به خانه‌ی $n$ برسیم و در هر حرکت می‌توانیم یک یا دو خانه جلو برویم. چند مسیر مختلف وجود دارد؟

#### راه حل

اگر `#!cpp dp[i]` تعداد راه‌های رسیدن به خانه‌ی $i$ باشد، آخرین حرکت یا از $i-1$ آمده یا از $i-2$؛ پس $dp[i] = dp[i-1] + dp[i-2]$ که دقیقا رابطه‌ی فیبوناچی است، با پایه‌ی $dp[0] = dp[1] = 1$.

!!! tip "پایه و کران جواب"
    از خانه‌ی صفر به خودش یک راه داریم: هیچ حرکتی نکنیم. برای $n=0$ همین جواب را برمی‌گردانیم چون خانه‌ی یک اصلا وجود ندارد. با این پایه‌ها جواب $F_{n+1}$ است، نه $F_n$؛ پس برای جواب دقیق با `#!cpp long long` باید $0\leq n\leq91$ باشد.

```cpp linenums="1"

long long countWays(int n) {
    if (n == 0) return 1;
    vector<long long> dp(n + 1);
    dp[0] = 1;
    dp[1] = 1;
    for (int i = 2; i <= n; i++)
        dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}
```

البته همه‌ی دی‌پی‌های یک‌بعدی به جمع دو حالت قبلی ختم نمی‌شوند. اگر ایستادن روی خانه‌ی $i$ هزینه‌ی $cost_i$ داشته باشد و کمترین هزینه‌ی رسیدن به $n$ را بخواهیم، رابطه $dp[i] = \min(dp[i-1], dp[i-2]) + cost_i$ می‌شود؛ یا اگر بیشترین امتیاز را بخواهیم ممکن است رابطه‌ای مانند $dp[i] = \max(dp[i-1], dp[i-2] + a_i)$ داشته باشیم. مهم نیست عملیات انتقال جمع، کمینه یا بیشینه باشد؛ مهم این است که جواب هر حالت از روی چند حالت کوچک‌تر ساخته شود.

### دی‌پی دوبعدی

گاهی یک متغیر برای توصیف حالت کافی نیست و به دو متغیر نیاز داریم؛ در این صورت جدولی دوبعدی می‌سازیم که هر خانه‌اش جواب یک زیرمسئله است.

#### مسئله

روی جدولی $n \times m$ از خانه‌ی بالا-چپ شروع می‌کنیم و فقط می‌توانیم به راست یا پایین برویم. به چند طریق می‌توان به خانه‌ی پایین-راست رسید؟

#### راه حل

اگر `#!cpp dp[i][j]` تعداد راه‌های رسیدن به خانه‌ی $(i, j)$ باشد، آخرین حرکت یا از خانه‌ی بالایی بوده یا از خانه‌ی سمت چپ:

$$dp[i][j] = dp[i-1][j] + dp[i][j-1]$$

فرض می‌کنیم $n,m\geq1$ و تعداد مسیرها در `#!cpp long long` جا می‌شود. خانه‌ی شروع را به خاطر مسیر خالی $1$ می‌گذاریم و جدول را سطر به سطر پر می‌کنیم. در سطر اول خانه‌ی بالا و در ستون اول خانه‌ی چپ نداریم، پس فقط همسایه‌های موجود را در جمع می‌آوریم. اگر سوال باقی‌مانده بخواهد، بعد از **هر جمع** آن را می‌گیریم، نه فقط موقع چاپ.

```cpp linenums="1"

vector<vector<long long>> dp(n, vector<long long>(m, 0));
dp[0][0] = 1;

for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        if (i > 0) dp[i][j] += dp[i - 1][j];
        if (j > 0) dp[i][j] += dp[i][j - 1];
    }
}
```

هر خانه در $O(1)$ محاسبه می‌شود، پس زمان و حافظه $O(nm)$ است. نمونه‌های دیگری از دی‌پی دوبعدی را در [کوله‌پشتی](/Level2/knapsack/)، [LIS و LCS](/Level2/lis_lcs/) و [دی‌پی بازه‌ای](/Level2/dplr/) می‌بینید. در مباحث پیشرفته‌تر دی‌پی سه‌بعدی و بیشتر هم داریم، اما ایده همان است و فقط تعداد پارامترهای حالت بیشتر می‌شود.

### اشتباهات رایج

+ **تعریف مبهم حالت:** اگر معنای `#!cpp dp[i]` دقیق نباشد، نوشتن رابطه‌ی انتقال تقریبا غیرممکن است.
+ **فراموش کردن حالت‌های پایه:** یک پایه‌ی اشتباه، کل جدول را خراب می‌کند.
+ **ترتیب اشتباه محاسبه:** اگر `#!cpp dp[i]` به `#!cpp dp[i-1]` وابسته باشد ولی جدول را از آخر پر کنیم، هنگام محاسبه مقدار لازم هنوز آماده نیست.
+ **حافظه‌ی بی‌دلیل:** وقتی فقط چند حالت قبلی لازم است، نگه داشتن کل جدول اتلاف حافظه است.
+ **نوع داده‌ی نامناسب:** برای پاسخ دقیق، ابتدا مطمئن شوید همه‌ی مقادیر میانی هم در نوع انتخابی جا می‌شوند. اگر مسئله باقی‌مانده خواسته، در هر مرحله آن را بگیرید.

### چگونه دی‌پی را تشخیص دهیم؟

قانون قطعی وجود ندارد، اما چند نشانه کمک می‌کند. اگر مسئله **بهترین جواب** (کمترین هزینه، بیشترین امتیاز، بلندترین دنباله) یا **تعداد راه‌ها** یا **امکان‌پذیر بودن** یک کار را می‌خواهد و جواب هر حالت از روی چند حالت کوچک‌تر به دست می‌آید، احتمالا با یک مسئله‌ی دی‌پی روبه‌رو هستید. همچنین اگر در یک راه حل بازگشتی دیدید تابعی با ورودی یکسان بارها صدا زده می‌شود، همان‌جا می‌توان با ذخیره‌ی جواب‌ها یا پر کردن جدول آن را بهینه کرد.

!!! tip "تفاوت با تقسیم و حل"
    در [تقسیم و حل](/Level1/divide/) هم مسئله به زیرمسئله‌های کوچک‌تر شکسته می‌شود، اما آن زیرمسئله‌ها معمولا مستقل‌اند و هر کدام فقط یک بار حل می‌شوند (مثل دو نیمه‌ی آرایه در مرج سورت). در بسیاری از مسائل دی‌پی زیرمسئله‌ها با هم هم‌پوشانی دارند و اگر جوابشان را ذخیره نکنیم، بارها حل می‌شوند.

در پایان یادتان باشد که دی‌پی مجموعه‌ای از فرمول‌های حفظ‌کردنی نیست؛ روشی است برای شکستن یک مسئله‌ی بزرگ به زیرمسئله‌های کوچک‌تر و استفاده‌ی دوباره از جواب آن‌ها. هرچه مسئله‌ی بیشتری حل کنید، سریع‌تر حالت مناسب را پیدا می‌کنید.

### منابع بیشتر

+ [Introduction to DP](https://usaco.guide/gold/intro-dp)
+ [Dynamic Programming - CPH](https://usaco.guide/CPH.pdf#page=75)
+ [DP Tutorial and Problem List](https://codeforces.com/blog/entry/67679)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Frog 1](https://atcoder.jp/contests/dp/tasks/dp_a){:target="_blank"}|800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Dice Combinations](https://cses.fi/problemset/task/1633){:target="_blank"}|900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Grid Paths I](https://cses.fi/problemset/task/1638){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Vacation](https://atcoder.jp/contests/dp/tasks/dp_c){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Coin Combinations I](https://cses.fi/problemset/task/1635){:target="_blank"}|1100|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Another Permutation Problem](https://codeforces.com/problemset/problem/1859/C){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Stones](https://atcoder.jp/contests/dp/tasks/dp_k){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Array Description](https://cses.fi/problemset/task/1746){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Boredom](https://codeforces.com/contest/455/problem/A){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Mortal Kombat Tower](https://codeforces.com/contest/1418/problem/C){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[k-Tree](https://codeforces.com/problemset/problem/431/C){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Permutation Game](https://codeforces.com/problemset/problem/1033/C){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Candies](https://atcoder.jp/contests/dp/tasks/dp_m){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Flowers](https://codeforces.com/problemset/problem/474/D){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Barcode](https://codeforces.com/problemset/problem/225/C){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Counting Towers](https://cses.fi/problemset/task/2413){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Multiplicity](https://codeforces.com/contest/1061/problem/C){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Logo Turtle](https://codeforces.com/problemset/problem/132/C){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Inversions problem](https://codeforces.com/problemset/problem/513/G1){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Inversion Value of a Permutation](https://codeforces.com/problemset/problem/2145/D){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Inversion Graph Coloring (Easy Version)](https://codeforces.com/problemset/problem/2143/D1){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Make The Fence Great Again](https://codeforces.com/contest/1221/problem/D){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Magic Will Save the World](https://codeforces.com/contest/1862/problem/F){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Easy Problem](https://codeforces.com/contest/1096/problem/D){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Sushi](https://atcoder.jp/contests/dp/tasks/dp_j){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Mr. Kitayuta, the Treasure Hunter](https://codeforces.com/problemset/problem/505/C){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Permutation](https://atcoder.jp/contests/dp/tasks/dp_t){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Riding in a Lift](https://codeforces.com/problemset/problem/479/E){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Beautiful Array](https://codeforces.com/contest/1155/problem/D){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Increasing Frequency](https://codeforces.com/contest/1082/problem/E){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Pokémon Army (hard version)](https://codeforces.com/contest/1420/problem/C2){:target="_blank"}|2100|<details> <summary>Spoiler</summary> <ul><li>[الگوریتم های حریصانه](/Level1/greedy){:target="_blank"}</li> <li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li> <li>segment</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Pictures with Kittens (hard version)](https://codeforces.com/problemset/problem/1077/F2){:target="_blank"}|2100|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Jongmah](https://codeforces.com/problemset/problem/1110/D){:target="_blank"}|2200|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Group Projects](https://codeforces.com/contest/626/problem/F){:target="_blank"}|2400|<details> <summary>Spoiler</summary> <ul><li>[برنامه نویسی پویا (Dynamic Programming)](/Level2/dp){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
