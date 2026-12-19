--- 
hide:
  - footer
comments: true
---
# انتخاب و سوالات ترکیبیاتی

## توضیحات 
فرض کنید از بین $5$ نفر می‌خواهیم دو نفر را برای مسابقه انتخاب کنیم. اگر یکی کاپیتان باشد و دیگری هم‌تیمی‌اش، آیا تعداد حالت‌ها با وقتی که هر دو نقش یکسانی دارند فرق می‌کند؟ برای جواب دادن به این سوال اول باید مشخص کنیم چه چیزهایی را دو حالت متفاوت می‌دانیم.

### اصل جمع و اصل ضرب

برای رفتن از خانه به مدرسه $3$ خط اتوبوس و $2$ خط مترو داریم. اگر فقط یکی از این خط‌ها را انتخاب کنیم، $3+2=5$ راه داریم. وقتی حالت‌ها را به دسته‌هایی تقسیم می‌کنیم که هیچ حالتی در دو دسته نیست، تعداد اعضای دسته‌ها را **جمع** می‌کنیم.

حالا فرض کنید اول باید با یکی از $3$ اتوبوس به ایستگاه برسیم و بعد از آن با یکی از $2$ خط مترو به مدرسه برویم. برای **هر** انتخاب مرحله‌ی اول، دو انتخاب در مرحله‌ی دوم داریم؛ پس $3\times 2=6$ راه داریم. به این قاعده **اصل ضرب** می‌گوییم.

!!! tip "اگر تعداد انتخاب‌ها فرق کند چه؟"
    اگر از ایستگاه اتوبوس اول دو راه و از هر کدام از دو ایستگاه دیگر فقط یک راه داشته باشیم، جواب $2+1+1=4$ است. نمی‌توانیم تعداد راه‌های مرحله‌ی دوم را برای همه‌ی انتخاب‌ها یکسان بگیریم.

### جایگشت و فاکتوریل

برای چیدن $n$ نفر متفاوت در یک صف، نفر اول را به $n$ روش انتخاب می‌کنیم. برای جای دوم $n-1$ نفر باقی می‌ماند و به همین ترتیب تا آخر فقط یک نفر می‌ماند. هر ترتیب را یک **جایگشت** می‌گوییم و تعداد جایگشت‌ها برابر است با:

$$n!=n\times(n-1)\times\dots\times 1$$

به این مقدار فاکتوریل $n$ می‌گوییم. برای صف خالی هم دقیقا یک حالت داریم (هیچ‌کس را نچینیم)، پس $0!=1$ است. اگر فقط $r$ جای اول را پر کنیم، بعد از $r$ انتخاب متوقف می‌شویم و جواب $\frac{n!}{(n-r)!}$ است.

### انتخاب بدون تکرار

در مثال اول، برای انتخاب کاپیتان و هم‌تیمی‌اش $5\times4=20$ حالت داریم. اگر نقش‌ها یکسان باشند، انتخاب علی و سارا با انتخاب سارا و علی فرقی ندارد؛ هر تیم دو بار شمرده شده است. پس $10$ تیم داریم.

به طور کلی هر گروه $r$ نفره را به $r!$ روش می‌توان چید. بنابراین تعداد انتخاب‌های $r$تایی از $n$ عضو متفاوت، **بدون توجه به ترتیب**، برابر است با:

$$C(n,r)=\binom{n}{r}=\frac{n!}{r!(n-r)!}$$

برای $n$ نامنفی، اگر $r<0$ یا $r>n$ باشد، تعداد انتخاب‌ها صفر است. انتخاب هیچ عضوی و انتخاب همه‌ی اعضا هم هر کدام یک راه دارند.

??? success "دو اتحاد کاربردی"
    + انتخاب $r$ نفر همان مشخص کردن $n-r$ نفری است که انتخاب نمی‌شوند. پس $\binom nr=\binom n{n-r}$.
    + برای هر عضو دو حالت داریم: آن را برداریم یا برنداریم. پس $2^n$ زیرمجموعه داریم. اگر همین زیرمجموعه‌ها را بر اساس اندازه دسته‌بندی کنیم، به مجموع یک سطر از جدول انتخاب می‌رسیم:

    $$\sum_{r=0}^n\binom nr=2^n$$

### انتخاب با تکرار و معادله‌ی سیاله

می‌خواهیم $5$ بستنی از $3$ طعم بخریم. ترتیب خرید مهم نیست و از هر طعم هر چند تا که بخواهیم موجود است. اگر تعداد بستنی‌های هر طعم را با $x_1,x_2,x_3$ نشان دهیم، هر خرید دقیقا یک جواب صحیح نامنفی معادله‌ی $x_1+x_2+x_3=5$ است.

???+ success "راه حل: ستاره و میله"
    برای هر بستنی یک ستاره می‌گذاریم و با دو میله طعم‌ها را جدا می‌کنیم. مثلا $\star\star\mid\mid\star\star\star$ یعنی $(2,0,3)$. دو میله‌ی کنار هم یعنی از طعم وسط نخریده‌ایم. میله می‌تواند در ابتدا یا انتها هم باشد.

    از $7$ جایگاه، دو جایگاه را برای میله‌ها انتخاب می‌کنیم و بقیه ستاره‌اند. هر چیدمان یک خرید را مشخص می‌کند و برعکس؛ پس جواب $\binom72=21$ است.

به همین ترتیب برای $k\geq1$ و $n\geq0$، تعداد جواب‌های صحیح **نامنفی** معادله‌ی $x_1+\dots+x_k=n$ برابر $\binom{n+k-1}{k-1}$ است؛ چون $n$ ستاره و $k-1$ میله داریم. اگر همه‌ی $x_i$ها باید مثبت باشند، اول به هر کدام یک واحد می‌دهیم. برای $n<k$ جوابی نداریم و در غیر این صورت $n-k$ ستاره می‌ماند و جواب $\binom{n-1}{k-1}$ است.

### شمول و عدم شمول

بین $1$ تا $30$ چند عدد بر $2$ یا $3$ بخش‌پذیرند؟ $15$ مضرب $2$ و $10$ مضرب $3$ داریم، ولی $5$ مضرب $6$ را دو بار شمرده‌ایم. پس جواب $15+10-5=20$ است. در واقع برای دو مجموعه‌ی $A,B$ داریم:

$$|A\cup B|=|A|+|B|-|A\cap B|$$

برای سه مجموعه، بعد از جمع تعداد اعضا، اشتراک‌های دوتایی را کم می‌کنیم. عضوی که در هر سه بوده سه بار اضافه و سه بار کم شده است؛ برای این که یک بار شمرده شود، اندازه‌ی اشتراک هر سه را یک بار اضافه می‌کنیم.

### مسئله: محاسبه‌ی انتخاب

از این‌جا به بعد می‌خواهیم برای $n$ نامنفی، باقی‌مانده‌ی $\binom nr$ را بر $MOD=10^9+7$ به دست آوریم. بسته به اندازه‌ی $n$ و تعداد پرسش‌ها، روش‌های مختلفی داریم.

#### مرور وارون ضربی

همان‌طور که در [درس فرما](/Level2/fermat/) دیدیم، برای تقسیم بر $b$ به پیمانه‌ی اول، اگر $b$ مضرب پیمانه نباشد، به جای تقسیم در $b^{MOD-2}$ ضرب می‌کنیم. مثلا به پیمانه‌ی $7$، وارون $2$ برابر $4$ است. برای محاسبه‌ی $\frac{10}{2}$، نمی‌توانیم باقی‌مانده‌ی $10$ یعنی $3$ را با تقسیم صحیح بر $2$ تقسیم کنیم؛ باید $3\times4$ را حساب کنیم که باقی‌مانده‌اش $5$ است.

!!! warning "تفریق پیمانه‌ای"
    برای دو باقی‌مانده‌ی $a,b$ در بازه‌ی $[0,MOD-1]$ از `#!cpp (a - b + MOD) % MOD` استفاده کنید. مثلا به پیمانه‌ی $7$، برای $2-5$ جواب $4$ است، نه $-3$. یک بار اضافه کردن پیمانه کافی است چون اختلاف دو باقی‌مانده از $-MOD$ بزرگ‌تر است.

### محاسبه با یک حلقه

به جای محاسبه‌ی سه فاکتوریل، عامل‌های مشترک را ساده می‌کنیم. مثلا برای $\binom{8}{3}$ صورت $6\times7\times8$ و مخرج $1\times2\times3$ است. کافی است دو حاصل‌ضرب را جداگانه حساب کنیم و فقط یک بار وارون بگیریم.

```cpp linenums="1"

const int MOD = 1e9 + 7;

long long power(long long a, long long b) {
    long long res = 1;
    while (b) {
        if (b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

long long chooseLoop(int n, int r) {
    if (r < 0 || r > n) return 0;
    r = min(r, n - r);
    long long num = 1, den = 1;
    for (int i = 1; i <= r; i++) {
        num = num * (n - r + i) % MOD;
        den = den * i % MOD;
    }
    return num * power(den, MOD - 2) % MOD; // (1)!
}
```

1. بعد از استفاده از تقارن، فرض می‌کنیم $r<MOD$ تا هیچ‌کدام از عامل‌های مخرج مضرب پیمانه نباشند. زمان $O(r+\log MOD)$ و حافظه‌ی کمکی $O(1)$ است.

??? tip "اگر جواب دقیق را بخواهیم چه؟"
    در حساب معمولی، از $1$ شروع می‌کنیم و در مرحله‌ی $i$ ابتدا در $n-r+i$ ضرب و سپس بر $i$ تقسیم می‌کنیم. بعد از تقسیم، مقدار دقیقا $\binom{n-r+i}{i}$ است؛ پس تقسیم باقی‌مانده ندارد. اما **پیش** از تقسیم، حاصل ضرب $i\binom{n-r+i}{i}$ است. این مقدار با افزایش $i$ کم نمی‌شود و برای $r>0$ حداکثرش $r\binom nr$ است. اگر فقط جواب نهایی در نوع عددی ما جا می‌شود، باید قبل از ضرب از نوع بزرگ‌تری استفاده کنیم. این تقسیم صحیح را نمی‌توان بعد از گرفتن باقی‌مانده انجام داد.

### رابطه‌ی پاسکال

روش دیگر استفاده از رابطه‌ی پاسکال است:

$$\binom{n}{r} = \binom{n-1}{r-1} + \binom{n-1}{r}$$

با حالت‌های پایه‌ی $\binom{n}{0} = \binom{n}{n} = 1$. ایده این است که جدولی مانند `#!cpp dp[n][r]` بسازیم و مقادیر را از $n$های کوچک به بزرگ پر کنیم؛ هر خانه از دو خانه‌ی سطر قبلی به دست می‌آید.

??? success "اثبات"
    عضو $n$ام را در نظر بگیرید. هر انتخاب $r$تایی یا شامل این عضو است (و باید $r-1$ عضو دیگر را از $n-1$ عضو باقی‌مانده انتخاب کنیم) یا شامل آن نیست (و باید هر $r$ عضو را از $n-1$ عضو باقی‌مانده انتخاب کنیم). این دو دسته هم‌پوشانی ندارند و همه‌ی حالت‌ها را می‌پوشانند.

```cpp linenums="1"

long long choosePascal(int n, int r) {
    if (r < 0 || r > n) return 0;
    r = min(r, n - r);
    vector<vector<long long>> dp(n + 1, vector<long long>(r + 1, 0));
    dp[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        dp[i][0] = 1;
        for (int j = 1; j <= min(i, r); j++)
            dp[i][j] = (dp[i - 1][j - 1] + dp[i - 1][j]) % MOD;
    }
    return dp[n][r];
}
```

#### پیچیدگی زمانی

سطر کامل $i$ از ستون صفر تا $i$، یعنی $i+1$ خانه دارد. در کد بالا با همان `#!cpp MOD` قبلی فقط تا ستون $r$ را می‌سازیم؛ خانه‌های بالای قطر صفرند، پس روی قطر هم رابطه مقدار $1$ می‌دهد. مثلا برای $\binom{67}{66}$ با تقارن فقط ستون‌های صفر و یک لازم‌اند. زمان و حافظه $O((n+1)(r+1))$ و در بدترین حالت $O(n^2)$ است. چون تقسیمی نداریم این روش برای پیمانه‌ی مرکب هم کار می‌کند.

!!! tip "نکته"
    اگر فقط یک سطر خاص را می‌خواهیم، با نگه داشتن دو سطر آخر می‌توان حافظه را به $O(n)$ کاهش داد.

### محاسبه به پیمانه‌ی یک عدد اول

در بیشتر سوالات مسابقه‌ای جواب را به پیمانه‌ی عددی اول مانند $MOD = 10^9 + 7$ می‌خواهند و $n$ می‌تواند تا $10^6$ یا بیشتر باشد؛ در این شرایط جدول $O(n^2)$ قابل استفاده نیست. ایده این است که فاکتوریل‌ها را به پیمانه‌ی $MOD$ از قبل حساب کنیم:

$$\binom{n}{r} \equiv fact[n] \times invfact[r] \times invfact[n-r] \pmod{MOD}$$

که در آن $fact[i] = i!$ و $invfact[i] = (i!)^{-1}$ به پیمانه‌ی $MOD$ هستند.

این بار تعداد پرسش‌ها زیاد است. به جای محاسبه‌ی مخرج برای هر پرسش، وارون فاکتوریل‌ها را هم ذخیره می‌کنیم. تنها $invfact[MAX-1]$ را با [توان دودویی](/Level2/power/) حساب می‌کنیم و بقیه را به ترتیب نزولی از رابطه‌ی زیر به دست می‌آوریم:

$$invfact[i] = invfact[i+1] \times (i+1)$$


!!! warning "کران پیش‌پردازش"
    در این کد مستقل باید $0 \leq n < MAX$ و $MAX-1 < MOD$ باشد. اگر آخرین فاکتوریل شامل خود پیمانه باشد، باقی‌مانده‌اش صفر است و نمی‌توانیم محاسبه‌ی وارون‌ها را از آن شروع کنیم، حتی اگر پیمانه اول باشد.


```cpp linenums="1"

const int MOD = 1e9 + 7;
const int MAX = 1e6 + 5;

long long fact[MAX], invfact[MAX];

long long power(long long a, long long b) {
    long long res = 1;
    while (b) {
        if (b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

void init() {
    fact[0] = 1;
    for (int i = 1; i < MAX; i++)
        fact[i] = fact[i - 1] * i % MOD;

    invfact[MAX - 1] = power(fact[MAX - 1], MOD - 2); // (1)!
    for (int i = MAX - 2; i >= 0; i--)
        invfact[i] = invfact[i + 1] * (i + 1) % MOD; // (2)!
}

long long nCr(int n, int r) {
    if (r > n || r < 0) return 0;
    return fact[n] * invfact[r] % MOD * invfact[n - r] % MOD;
}

int main() {
    init();
    cout << nCr(5, 2) << endl;       // 10
    cout << nCr(10, 3) << endl;      // 120
    cout << nCr(1000000, 500000) << endl;
}
```

1. تنها جایی که از توان دودویی استفاده می‌کنیم.

2. چون $(i+1)! = (i+1) \times i!$ است، داریم $\frac{1}{i!} = \frac{i+1}{(i+1)!}$.

#### پیچیدگی زمانی

پیش‌پردازش از $O(MAX + \log MOD)$ زمان می‌برد و بعد از آن هر پرسش $\binom{n}{r}$ در $O(1)$ جواب داده می‌شود.

!!! warning ""
    اگر پیمانه اول نیست، به جای استفاده از توان $MOD-2$ می‌توانید از رابطه‌ی پاسکال استفاده کنید.

### منابع بیشتر

+ [Binomial Coefficients](https://cp-algorithms.com/combinatorics/binomial-coefficients.html)
+ [nCr and Modular Inverse](https://codeforces.com/blog/entry/63711)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Combinations](https://leetcode.com/problems/combinations/){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[توابع بازگشتی](/Level1/recursive){:target="_blank"}</li> <li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-leetcode: [LeetCode](https://leetcode.com/){:target="_blank"}|
|[Binomial Coefficients](https://cses.fi/problemset/task/1079){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Creating Strings II](https://cses.fi/problemset/task/1715){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Bouquet](https://atcoder.jp/contests/abc156/tasks/abc156_d){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Distributing Apples](https://cses.fi/problemset/task/1716){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Cyclic Permutations](https://codeforces.com/problemset/problem/1391/C){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Binary Search](https://codeforces.com/problemset/problem/1436/C){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Christmas Party](https://cses.fi/problemset/task/1717){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Almost Identity Permutations](https://codeforces.com/problemset/problem/888/D){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Permutation Cuts](https://codeforces.com/problemset/problem/2249/B){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Reordering](https://atcoder.jp/contests/abc234/tasks/abc234_f){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Yet Another Problem On a Subsequence](https://codeforces.com/problemset/problem/1000/D){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Small Permutation Problem (Easy Version)](https://codeforces.com/problemset/problem/1909/F1){:target="_blank"}|2200|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Phoenix and Computers](https://codeforces.com/problemset/problem/1515/E){:target="_blank"}|2200|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Gerald and Giant Chess](https://codeforces.com/contest/559/problem/C){:target="_blank"}|2200|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Devu and Flowers](https://codeforces.com/contest/451/problem/E){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Natasha, Sasha and the Prefix Sums](https://codeforces.com/problemset/problem/1204/E){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Team Work](https://codeforces.com/problemset/problem/932/E){:target="_blank"}|2400|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Sasha and Interesting Fact from Graph Theory](https://codeforces.com/problemset/problem/1109/D){:target="_blank"}|2400|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Baby Ehab Plays with Permutations](https://codeforces.com/problemset/problem/1516/E){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Sky Full of Stars](https://codeforces.com/problemset/problem/997/C){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Path Counting](https://codeforces.com/problemset/problem/954/H){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[The Top Scorer](https://codeforces.com/problemset/problem/1096/E){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Cowslip Collections](https://codeforces.com/problemset/problem/645/F){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Clues](https://codeforces.com/problemset/problem/156/D){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[BBQ Hard](https://atcoder.jp/contests/agc001/tasks/agc001_e){:target="_blank"}|2600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Eulerian Number](https://judge.yosupo.jp/problem/eulerian_number){:target="_blank"}|2600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|yosupo|
|[Balanced Domino Placements](https://codeforces.com/problemset/problem/1237/F){:target="_blank"}|2600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Thoroughly Bureaucratic Organization](https://codeforces.com/problemset/problem/201/E){:target="_blank"}|2600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Ksenia and Combinatorics](https://codeforces.com/problemset/problem/382/E){:target="_blank"}|2600|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Piling Up](https://atcoder.jp/contests/agc013/tasks/agc013_d){:target="_blank"}|2700|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Partitions](https://codeforces.com/problemset/problem/961/G){:target="_blank"}|2700|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[~K Perm Counting](https://atcoder.jp/contests/agc005/tasks/agc005_d){:target="_blank"}|2700|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
