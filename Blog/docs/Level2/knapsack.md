--- 
hide:
  - footer
comments: true
---
# knapsack dp (سوال کوله پشتی)

## توضیحات 
در مسئله‌ی کوله‌پشتی (Knapsack) یک کوله‌پشتی با حجم مشخص و تعدادی وسیله داریم که حجم هر کدام داده شده است. می‌خواهیم تعدادی از وسیله‌ها را طوری در کوله‌پشتی بگذاریم که بیشترین فضای ممکن از آن پر شود. (فرض کنید شکل وسیله‌ها طوری است که فضای خالی بین آن‌ها نمی‌ماند.) این مسئله یکی از کلاسیک‌ترین مثال‌های [برنامه‌نویسی پویا](/Level2/dp/) است و الگوی حل آن در سوالات زیادی تکرار می‌شود.

### مسئله

$n$ وسیله داریم که حجم وسیله‌ی $i$ام برابر $a_i$ است و حجم کوله‌پشتی $w$ است. بیشترین حجمی که می‌توان از کوله‌پشتی پر کرد چقدر است؟ می‌خواهیم مسئله را در $O(n \times w)$ حل کنیم.

در این درس حجم‌ها عدد صحیح مثبت و ظرفیت عدد صحیح نامنفی است. تا قبل از بخش «نامحدود»، از هر وسیله فقط یک نسخه داریم (کوله‌پشتی صفر و یک). در کدهای با آرایه‌ی ثابت فرض می‌کنیم $n\leq100$ و $w\leq10^5$. چون شماره‌ی سطرها از صفر تا $n$ و ستون‌ها از صفر تا $w$ است، ظرفیت آرایه‌ها را کمی بیشتر از این کران‌ها می‌گیریم. هر کد را جداگانه در نظر بگیرید.

### راه حل

آرایه‌ی دوبعدی $dp$ به ابعاد $(n+1) \times (w+1)$ تعریف می‌کنیم و می‌گوییم $dp_{i, j}$ برابر یک است اگر بتوان با استفاده از $i$ وسیله‌ی اول دقیقا حجم $j$ را پر کرد؛ یعنی زیرمجموعه‌ای از $i$ وسیله‌ی اول وجود داشته باشد که مجموع حجمشان $j$ باشد. در غیر این صورت $dp_{i, j}$ صفر است. جواب مسئله بزرگ‌ترین $j$ است که $dp_{n, j}$ یک باشد.

**پایه:** با صفر وسیله فقط می‌توان حجم صفر را ساخت؛ پس $dp_{0, 0} = 1$ و بقیه‌ی خانه‌های سطر صفر برابر صفرند.

**رابطه‌ی بازگشتی:** برای محاسبه‌ی $dp_{i, j}$ دو حالت داریم:

1. از وسیله‌ی $i$ام استفاده نشده است. در این حالت باید بتوان با $i-1$ وسیله‌ی اول حجم $j$ را پر کرد، یعنی $dp_{i-1, j} = 1$.
2. از وسیله‌ی $i$ام استفاده شده است. در این حالت باید $a_i \leq j$ باشد و بتوان با $i-1$ وسیله‌ی اول حجم $j - a_i$ را پر کرد، یعنی $dp_{i-1, j-a_i} = 1$.

اگر حداقل یکی از دو حالت برقرار باشد $dp_{i, j} = 1$ و در غیر این صورت $dp_{i, j} = 0$ است.

### کد

```cpp linenums="1"
const int N = 100 + 5, W = 100000 + 5;
bool dp[N][W];
int a[N];

int main() {
    int n, w; cin >> n >> w;
    for (int i = 1; i <= n; i++) cin >> a[i];

    dp[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= w; j++) {
            dp[i][j] = dp[i - 1][j]; // (1)!
            if (j >= a[i] && dp[i - 1][j - a[i]]) dp[i][j] = 1; // (2)!
        }
    }

    int ans = 0;
    for (int j = 1; j <= w; j++) if (dp[n][j]) ans = j;
    cout << ans << endl;
}
```

1. حالت اول: وسیله‌ی $i$ام را برنمی‌داریم.

2. حالت دوم: وسیله‌ی $i$ام را برمی‌داریم.

### پیچیدگی زمانی

هر خانه‌ی جدول در $O(1)$ پر می‌شود، پس زمان و حافظه هر دو از $O(n \times w)$ هستند.

### بهینه‌سازی حافظه

اگر دقت کنید، برای پر کردن سطر $i$ام فقط به سطر $i-1$ام نیاز داریم. پس اگر سطرها را به ترتیب پر کنیم، نگه داشتن کل جدول بی‌فایده است و دو سطر کافی است. با این کار حافظه‌ی جدول به $O(w+1)$ می‌رسد و با احتساب ورودی $O(n+w+1)$ حافظه نیاز داریم. برای این کار کافی است به جای اندیس $i$ از $i \bmod 2$ استفاده کنیم.

```cpp linenums="1" hl_lines="11 12 17"
const int N = 100 + 5, W = 100000 + 5;
bool dp[2][W];
int a[N];

int main() {
    int n, w; cin >> n >> w;
    for (int i = 1; i <= n; i++) cin >> a[i];

    dp[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= w; j++) {
            dp[i % 2][j] = dp[(i - 1) % 2][j];
            if (j >= a[i] && dp[(i - 1) % 2][j - a[i]]) dp[i % 2][j] = 1;
        }
    }

    int ans = 0;
    for (int j = 1; j <= w; j++) if (dp[n % 2][j]) ans = j;
    cout << ans << endl;
}
```

### کوله‌پشتی با ارزش

حالا فرض کنید هر وسیله علاوه بر حجم $a_i$، ارزش $b_i$ هم دارد و می‌خواهیم وسایلی را برداریم که در کوله‌پشتی جا شوند و مجموع ارزش آن‌ها بیشینه باشد. سعی کنید این حالت را هم در $O(n \times w)$ حل کنید.

!!! warning "نوع داده"
    ارزش هر وسیله را یک عدد صحیح نامنفی در محدوده‌ی `#!cpp int` فرض می‌کنیم، اما مجموع ارزش‌ها ممکن است بزرگ‌تر باشد. مثلا سه وسیله با ارزش هر کدام $10^9$ روی هم $3\times10^9$ ارزش دارند. در هر دو پیاده‌سازی جدول را از نوع `#!cpp long long` می‌گیریم تا خود جمع هم ۶۴ بیتی باشد. فرض می‌کنیم ارزش هر انتخاب مجاز در این نوع جا می‌شود.

??? success "راه حل"
    حل این حالت خیلی شبیه حالت قبل است. این بار $dp_{i, j}$ را برابر بیشترین ارزشی تعریف می‌کنیم که می‌توان با $i$ وسیله‌ی اول و کوله‌پشتی‌ای به حجم $j$ به دست آورد. جواب مسئله $dp_{n, w}$ است.

    **پایه:** با صفر وسیله هیچ ارزشی به دست نمی‌آید، پس $dp_{0, j} = 0$.

    **رابطه‌ی بازگشتی:** باز هم دو حالت داریم:

    1. وسیله‌ی $i$ام را برنمی‌داریم: بهترین جواب با $i-1$ وسیله‌ی اول و حجم $j$، یعنی $dp_{i-1, j}$.
    2. وسیله‌ی $i$ام را برمی‌داریم (به شرط $a_i \leq j$): ارزش $b_i$ را می‌گیریم و بقیه‌ی حجم یعنی $j - a_i$ را با $i-1$ وسیله‌ی اول به بهترین شکل پر می‌کنیم، یعنی $b_i + dp_{i-1, j-a_i}$.

    مقدار $dp_{i, j}$ بیشینه‌ی این دو حالت است. مانند قبل، نگه داشتن دو سطر از جدول کافی است.

    ```cpp linenums="1"
    const int N = 100 + 5, W = 100000 + 5;
    long long dp[2][W];
    int a[N], b[N];

    int main() {
        int n, w; cin >> n >> w;
        for (int i = 1; i <= n; i++) cin >> a[i];
        for (int i = 1; i <= n; i++) cin >> b[i];

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= w; j++) {
                dp[i % 2][j] = dp[(i - 1) % 2][j];
                if (j >= a[i])
                    dp[i % 2][j] = max(dp[i % 2][j], b[i] + dp[(i - 1) % 2][j - a[i]]);
            }
        }

        cout << dp[n % 2][w] << endl;
    }
    ```

    پیچیدگی زمانی $O(n \times w)$ و حافظه‌ی جدول $O(w+1)$ است.

!!! tip "نکته"
    حالت اول در واقع همین مسئله با $b_i = a_i$ است: بیشترین ارزش همان بیشترین حجم پرشده می‌شود.

### آرایه‌ی یک‌بعدی

روش $i \bmod 2$ کار می‌کند، اما در عمل روش رایج‌تر این است که فقط یک سطر نگه داریم و آن را «در جا» به‌روز کنیم. فرض کنید $dp_j$ همان سطر $i-1$ است و می‌خواهیم آن را به سطر $i$ تبدیل کنیم. رابطه‌ی $dp_{i, j} = \max(dp_{i-1, j},\ b_i + dp_{i-1, j-a_i})$ به خانه‌ی $j - a_i$ از سطر **قبل** نیاز دارد. اگر $j$ را از بزرگ به کوچک طی کنیم، وقتی به $j$ می‌رسیم خانه‌ی $j - a_i$ هنوز به‌روز نشده و مقدار سطر قبل را دارد؛ دقیقا همان چیزی که می‌خواهیم.

```cpp linenums="1"
const int N = 100 + 5, W = 100000 + 5;
long long dp[W];
int a[N], b[N];

int main() {
    int n, w; cin >> n >> w;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) cin >> b[i];

    for (int i = 1; i <= n; i++)
        for (int j = w; j >= a[i]; j--) // (1)!
            dp[j] = max(dp[j], b[i] + dp[j - a[i]]);

    cout << dp[w] << endl;
}
```

1. از ظرفیت $w$ شروع می‌کنیم و تا خود $a_i$ پایین می‌آییم. برای حجم‌های کوچک‌تر اصلا امکان برداشتن این وسیله نیست و مقدار قبلی درست است.

!!! danger "مهم"
    اگر حلقه‌ی $j$ را صعودی بنویسید، خانه‌ی $j - a_i$ قبل از $j$ به‌روز می‌شود و ممکن است خودش شامل وسیله‌ی $i$ باشد؛ یعنی یک وسیله را چند بار برمی‌دارید. این اشتباه رایج، جواب را به مسئله‌ی بخش بعد تبدیل می‌کند!

### کوله‌پشتی نامحدود

حالا فرض کنید از هر وسیله بی‌نهایت نسخه داریم و می‌توانیم هر کدام را چند بار برداریم. به این حالت کوله‌پشتی نامحدود (Unbounded Knapsack) می‌گویند. رابطه‌ی بازگشتی تغییر کوچکی می‌کند: وقتی وسیله‌ی $i$ام را برمی‌داریم، همچنان اجازه داریم دوباره از آن استفاده کنیم، پس به جای $dp_{i-1, j-a_i}$ باید از $dp_{i, j-a_i}$ استفاده کنیم:

$$dp_{i, j} = \max(dp_{i-1, j},\ b_i + dp_{i, j-a_i})$$

مثل قبل، جمله‌ی دوم فقط برای $j\geq a_i$ مجاز است. در این حالت مثبت بودن حجم مهم است: اگر وسیله‌ای با حجم صفر و ارزش مثبت داشته باشیم، می‌توانیم بی‌نهایت نسخه برداریم و دیگر بیشینه‌ی متناهی نداریم.

در نسخه‌ی یک‌بعدی این یعنی دقیقا همان کدی که در پنل بالا به عنوان اشتباه معرفی شد: کافی است حلقه‌ی $j$ را صعودی بنویسیم، چون این بار **می‌خواهیم** خانه‌ی $j - a_i$ قبلا با وسیله‌ی $i$ به‌روز شده باشد.

```cpp linenums="1" hl_lines="2"

for (int i = 1; i <= n; i++)
    for (int j = a[i]; j <= w; j++)
        dp[j] = max(dp[j], b[i] + dp[j - a[i]]);
```

!!! tip "نکته"
    جهت حلقه‌ی $j$ را از روی سطر مورد نیاز انتخاب کنید: نزولی برای استفاده از سطر قبل و صعودی برای استفاده‌ی دوباره از همین سطر.

#### مسئله: کمترین تعداد سکه

با تعداد نامحدودی سکه از هر مبلغ مثبت $a_i$، حداقل چند سکه لازم است تا **دقیقا** مبلغ $w$ را بسازیم؟

??? success "راه حل"
    فقط جایگزین کردن بیشینه با کمینه کافی نیست. مبلغ صفر با صفر سکه ساخته می‌شود و بقیه‌ی مبلغ‌ها در ابتدا دست‌نیافتنی‌اند. مثلا با سکه‌ی $3$ نمی‌توان $4$ را ساخت؛ اگر هزینه‌ی ساخت $1$ را صفر گذاشته باشیم، به اشتباه جواب یک سکه می‌شود.

    ```cpp linenums="1"
    vector<int> coins(w + 1, w + 1);
    coins[0] = 0;
    for (int i = 1; i <= n; i++)
        for (int j = a[i]; j <= w; j++)
            if (coins[j - a[i]] != w + 1)
                coins[j] = min(coins[j], coins[j - a[i]] + 1);
    cout << (coins[w] == w + 1 ? -1 : coins[w]);
    ```

    چون سکه‌ها مثبت‌اند، به بیش از $w$ سکه نیاز نداریم. بنابراین $w+1$ نشانه‌ی ناممکن بودن است. فقط از مبلغ قابل ساخت جلو می‌رویم و برای هر سکه یک واحد به تعداد اضافه می‌کنیم.

### بازسازی جواب در حالت صفر و یک

تا این‌جا فقط مقدار بهینه را حساب کردیم. اگر بخواهیم بدانیم دقیقا کدام وسیله‌ها برداشته شده‌اند، در این روش جدول کامل دوبعدی را نگه می‌داریم و از خانه‌ی جواب به عقب برمی‌گردیم. از $(i, j) = (n, w)$ شروع می‌کنیم و در هر مرحله بررسی می‌کنیم $dp_{i, j}$ از کدام حالت به دست آمده است:

+ اگر $dp_{i, j} = dp_{i-1, j}$ باشد، وسیله‌ی $i$ لازم نبوده؛ به $(i-1, j)$ می‌رویم.
+ در غیر این صورت وسیله‌ی $i$ برداشته شده؛ آن را به جواب اضافه می‌کنیم و به $(i-1, j - a_i)$ می‌رویم.

```cpp linenums="1"

vector<int> chosen;
int j = w;
for (int i = n; i >= 1; i--) {
    if (dp[i][j] != dp[i - 1][j]) { // (1)!
        chosen.push_back(i);
        j -= a[i];
    }
}
```

1. اگر مقدار با سطر قبل فرق دارد، تنها راه رسیدن به آن برداشتن وسیله‌ی $i$ بوده است.

این روش بازسازی $O(n)$ زمان می‌برد و چون از سطرهای قبلی استفاده می‌کند، برای آن جدول کامل با حافظه‌ی $O(nw)$ را نگه می‌داریم. در حالت نامحدود، بعد از برداشتن وسیله به $(i,j-a_i)$ می‌رویم و در همان سطر می‌مانیم؛ فقط وقتی از وسیله می‌گذریم $i$ را کم می‌کنیم.

### اگر ظرفیت خیلی بزرگ باشد چه؟

به حالت صفر و یک با ارزش برگردیم. اگر $w=10^9$ باشد، حتی یک سطر جدول قبلی هم خیلی بزرگ است. اما اگر $100$ وسیله داشته باشیم و ارزش هر کدام حداکثر $1000$ باشد، مجموع ارزش‌ها یعنی $V=\sum b_i$ حداکثر $10^5$ است. این بار جای حجم و ارزش را عوض می‌کنیم.

???+ success "راه حل: کمترین حجم برای هر ارزش"
    $dp[v]$ را کمترین حجم لازم برای رسیدن به ارزش **دقیقا** $v$ با وسایل بررسی‌شده می‌گیریم. بین دو انتخاب با ارزش یکسان، همیشه انتخاب سبک‌تر را می‌توان به جای سنگین‌تر به کار برد؛ پس بقیه را لازم نداریم.

    با هیچ وسیله‌ای فقط ارزش صفر قابل ساخت است. با رسیدن وسیله‌ی $i$ یا مقدار قبلی را نگه می‌داریم یا به حجم لازم برای ارزش $v-b_i$، حجم $a_i$ را اضافه می‌کنیم. مثل قبل، نزولی حرکت می‌کنیم تا وسیله تکرار نشود.

    ```cpp linenums="1"
    int V = 0;
    for (int i = 1; i <= n; i++) V += b[i];
    const long long INF = 1LL << 60;
    vector<long long> dp(V + 1, INF);
    dp[0] = 0;
    for (int i = 1; i <= n; i++)
        for (int v = V; v >= b[i]; v--)
            if (dp[v - b[i]] != INF) // (1)!
                dp[v] = min(dp[v], dp[v - b[i]] + a[i]);

    for (int v = V; v >= 0; v--)
        if (dp[v] <= w) { // (2)!
            cout << v;
            break;
        }
    ```

    1. از ارزش ناممکن انتقال نمی‌دهیم. با $n\leq100$ و حجم‌های حداکثر $10^9$، مجموع حجم‌ها از `#!cpp INF` کوچک‌تر است.
    2. اولین ارزش قابل دستیابی در پیمایش نزولی، بیشترین ارزشی است که در کوله جا می‌شود.

    مثلا با دو وسیله‌ی (حجم، ارزش) برابر $(6,3)$ و $(4,3)$، برای ارزش $3$ حجم $4$ و برای ارزش $6$ حجم $10$ لازم داریم. اگر ظرفیت $7$ باشد جواب $3$ است. زمان $O(n(V+1))$ و حافظه‌ی جدول $O(V+1)$ است؛ پس بسته به کران‌ها، از بین ظرفیت و مجموع ارزش‌ها بعد کوچک‌تر را انتخاب می‌کنیم.

### کاربرد: زیرمجموعه با مجموع مشخص

خیلی از سوالات ظاهرا ربطی به کوله‌پشتی ندارند، اما دقیقا همین هستند. معروف‌ترین آن‌ها مسئله‌ی مجموع زیرمجموعه (Subset Sum) است: آیا زیرمجموعه‌ای از اعداد $a_1, \dots, a_n$ وجود دارد که مجموعش دقیقا $s$ باشد؟ این همان مسئله‌ی اول این بخش است و $dp_{n, s}$ جواب آن است.

??? success "مثال: تقسیم به دو گروه با مجموع برابر"
    می‌خواهیم اعداد را به دو گروه با مجموع برابر تقسیم کنیم. اگر مجموع کل $S$ فرد باشد، جواب منفی است. در غیر این صورت کافی است بررسی کنیم زیرمجموعه‌ای با مجموع $\frac{S}{2}$ وجود دارد یا نه، چون بقیه‌ی اعداد خودبه‌خود مجموع $\frac{S}{2}$ خواهند داشت. پس جواب همان $dp_{n, S/2}$ است و در $O(n \times S)$ به دست می‌آید.

??? success "مثال: شمردن زیرمجموعه‌ها"
    اگر به جای «وجود دارد یا نه» بخواهیم **تعداد** زیرمجموعه‌هایی با مجموع $j$ را بشماریم، کافی است $dp$ را عدد صحیح تعریف کنیم و به جای «یا» دو حالت را با هم جمع کنیم:

    $$dp_{i, j} = dp_{i-1, j} + dp_{i-1, j-a_i}$$

    برای $a_i$های نامنفی، جمله‌ی دوم فقط وقتی وجود دارد که $j\geq a_i$ باشد. ابتدا تنها راه ساختن صفر، زیرمجموعه‌ی خالی است و بقیه‌ی تعدادها صفرند. در کد زیر مجموع هدف $w$ است و باقی‌مانده‌ی جواب را بر $10^9+7$ می‌خواهیم. برای $a_i=0$ هم تعدادها درست دو برابر می‌شوند: می‌توانیم این عضو را برداریم یا برنداریم.

    ```cpp linenums="1"

    vector<long long> dp(w + 1, 0);
    const long long mod = 1e9 + 7;

    dp[0] = 1;
    for (int i = 1; i <= n; i++)
        for (int j = w; j >= a[i]; j--)
            dp[j] = (dp[j] + dp[j - a[i]]) % mod;
    ```

    جواب در `#!cpp dp[w]` است.

### منابع بیشتر

+ [Knapsack Problem](https://cp-algorithms.com/dynamic_programming/knapsack.html)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Minimizing Coins](https://cses.fi/problemset/task/1634){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Coin Combinations II](https://cses.fi/problemset/task/1636){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Book Shop](https://cses.fi/problemset/task/1158){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Money Sums](https://cses.fi/problemset/task/1745){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Two Sets II](https://cses.fi/problemset/task/1093){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Colored Balls](https://codeforces.com/contest/1954/problem/D){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Writing Code](https://codeforces.com/problemset/problem/543/A){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Porcelain](https://codeforces.com/problemset/problem/148/E){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Dima and Salad](https://codeforces.com/problemset/problem/366/C){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Checkout Assistant](https://codeforces.com/problemset/problem/19/B){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[The Values You Can Make](https://codeforces.com/problemset/problem/687/C){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Fire](https://codeforces.com/problemset/problem/864/E){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Antimatter](https://codeforces.com/problemset/problem/383/D){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Knapsack](https://codeforces.com/contest/1132/problem/E){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[knapsack dp (سوال کوله پشتی)](/Level2/knapsack){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
