--- 
hide:
  - footer
comments: true
---
# تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد

## توضیحات 
در این درس $n$ مثبت است و فقط مقسوم‌علیه‌های مثبت را می‌شماریم. مقسوم‌علیه‌های یک عدد، اعدادی هستند که آن عدد بر آن‌ها بخش‌پذیر است. برای مثال مقسوم‌علیه‌های $12$ عبارت‌اند از $1, 2, 3, 4, 6, 12$ و در نتیجه $12$ شش مقسوم‌علیه دارد. همچنین به عددی بزرگ‌تر از ۱ که دقیقا دو مقسوم‌علیه ($1$ و خودش) داشته باشد، عدد اول می‌گوییم. در این بخش می‌خواهیم یاد بگیریم تعداد مقسوم‌علیه‌های یک عدد را بشماریم و اول بودن یک عدد را تشخیص دهیم.

### مسئله

عدد طبیعی $n$ داده شده است. می‌خواهیم دو تابع بنویسیم:

1. تابعی که تعداد مقسوم‌علیه‌های $n$ را حساب کند.
2. تابعی که مشخص کند $n$ اول است یا نه.

### راه حل ساده

ساده‌ترین کار این است که روی تمام اعداد $1$ تا $n$ حرکت کنیم و به ازای هر $i$ بررسی کنیم که آیا $n$ بر $i$ بخش‌پذیر است یا خیر. این روش از $O(n)$ زمان می‌برد و برای $n$های بزرگ (مثلا $10^9$) بسیار کند است.

### راه حل بهتر

نکته‌ی اصلی این است که اگر $d$ یک مقسوم‌علیه $n$ باشد، آنگاه $\frac{n}{d}$ هم یک مقسوم‌علیه $n$ است. بنابراین از هر جفت $(d, \frac{n}{d})$ حداقل یکی کوچک‌تر یا مساوی $\sqrt{n}$ است و کافی است فقط تا $\sqrt{n}$ پیمایش کنیم:

+ اگر $i$ مقسوم‌علیه $n$ باشد و $i \neq \frac{n}{i}$، دو مقسوم‌علیه $i$ و $\frac{n}{i}$ را می‌شماریم.
+ اگر $i = \frac{n}{i}$ باشد (یعنی $n = i^2$)، فقط یک مقسوم‌علیه می‌شماریم.

به این ترتیب پیچیدگی زمانی به $O(\sqrt{n})$ کاهش پیدا می‌کند.

### کد

```cpp linenums="1"

long long countDivisors(long long n) { // (1)!
    long long cnt = 0;
    for (long long i = 1; i * i <= n; i++) { // (2)!
        if (n % i == 0) {
            if (i * i == n) cnt++; // (3)!
            else cnt += 2;
        }
    }
    return cnt;
}
```

1. چون $n$ می‌تواند تا حدود $10^{12}$ باشد و $i \times i$ هم به همان اندازه بزرگ می‌شود، از `#!cpp long long` استفاده می‌کنیم؛ با `#!cpp int` حاصل $i \times i$ سرریز می‌کند.

2. به جای `#!cpp i <= sqrt(n)` از `#!cpp i * i <= n` استفاده می‌کنیم تا با خطای اعشاری روبه‌رو نشویم.

3. در این حالت $i$ و $\frac{n}{i}$ یکی هستند و نباید دو بار شمرده شوند.

### تشخیص اول بودن

عدد اول دقیقا ۲ مقسوم‌علیه دارد، پس می‌توانستیم از همان تابع بالا استفاده کنیم. اما برای $n \geq 2$ راه مستقیم‌تر این است که به دنبال یک مقسوم‌علیه بین $2$ تا $\sqrt{n}$ بگردیم؛ اگر چنین عددی پیدا نشد، $n$ اول است.

```cpp linenums="1"

bool isPrime(long long n) {
    if (n < 2) return false; // (1)!
    for (long long i = 2; i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

1. دقت کنید که $1$ تنها یک مقسوم‌علیه دارد و اول نیست.

!!! warning ""
    روش $O(\sqrt{n})$ برای اعداد تا حدود $10^{12}$ کاملا مناسب است. برای اعداد خیلی بزرگ‌تر (مثلا $10^{18}$) به الگوریتم‌های پیشرفته‌تری مانند آزمون میلر-رابین (Miller-Rabin) نیاز داریم که در سطوح بعدی به آن می‌پردازیم.

### فهرست مقسوم‌علیه‌ها

اگر خود مقسوم‌علیه‌ها را بخواهیم، کافی است به جای زیاد کردن شمارنده، دو عضو هر جفت را در یک وکتور بگذاریم:

```cpp linenums="1"
vector<long long> divisors(long long n) {
    vector<long long> ans;
    for (long long i = 1; i <= n / i; i++) {
        if (n % i != 0) continue;
        ans.push_back(i);
        if (i != n / i) ans.push_back(n / i);
    }
    return ans;
}
```

مثلا برای $36$ به ترتیب $1,36,2,18,3,12,4,9,6$ را می‌نویسیم. عدد $6$ با خودش جفت است، پس فقط یک بار آمده است. شرط `#!cpp i <= n / i` برای اعداد مثبت همان $i^2 \leq n$ است، ولی دیگر نگران سرریز ضرب نیستیم. زمان $O(\sqrt n)$ است و به اندازه‌ی خروجی حافظه می‌خواهیم. اگر ترتیب مهم است، در پایان فهرست را [مرتب](/Level1/sort/) کنید.

### تجزیه‌ی اعداد

#### مسئله

هر عدد صحیح بزرگ‌تر از یک را می‌توان به شکل حاصل‌ضرب اعداد اول نوشت. مثلا $180 = 2^2 \times 3^2 \times 5$. می‌خواهیم این عامل‌ها را با تکرارشان پیدا کنیم. برای $1$ فهرست خالی است.

#### راه حل

تمام اعداد از $2$ تا $\sqrt{n}$ را بررسی می‌کنیم. اگر $i$ مقسوم‌علیه $n$ بود، یک عامل اول پیدا کرده‌ایم؛ تا وقتی $n$ بر $i$ بخش‌پذیر است، آن را بر $i$ تقسیم می‌کنیم و سپس سراغ عدد بعدی می‌رویم. اگر در پایان $n > 1$ باقی ماند، خود آن هم یک عامل اول است.

برای $n = 180$: ابتدا با $2$ داریم $180 \rightarrow 90 \rightarrow 45$، سپس با $3$ داریم $45 \rightarrow 15 \rightarrow 5$ و در پایان $5$ باقی می‌ماند که خودش اول است.

??? success "چرا هر $i$ که عدد فعلی را می‌شمارد اول است؟"
    وقتی به $i$ می‌رسیم، همه‌ی عوامل اول کوچک‌تر از $i$ قبلا به طور کامل از $n$ حذف شده‌اند. پس اگر $n$ هنوز بر $i$ بخش‌پذیر باشد، $i$ نمی‌تواند عامل اول کوچک‌تری داشته باشد و در نتیجه اول است.

??? success "چرا تا $\sqrt{n}$ کافی است؟"
    شرط حلقه را با **باقی‌مانده‌ی فعلی** می‌سنجیم. اگر در پایان عددی بزرگ‌تر از یک باقی مانده و مرکب باشد، عامل اولی حداکثر برابر ریشه‌ی خودش دارد. اما همه‌ی این عامل‌ها را قبلا حذف کرده‌ایم! پس باقی‌مانده اول است. در مثال بالا $5$ حتی از ریشه‌ی ورودی اولیه هم کوچک‌تر است.

#### کد

```cpp linenums="1"

vector<long long> factorize(long long n) {
    vector<long long> factors;
    for (long long i = 2; i <= n / i; i++) {
        while (n % i == 0) { // (1)!
            factors.push_back(i);
            n /= i;
        }
    }
    if (n > 1) // (2)!
        factors.push_back(n);
    return factors;
}
```

1. تا وقتی $n$ بر $i$ بخش‌پذیر است، آن را تقسیم می‌کنیم.

2. اگر در پایان عددی بزرگ‌تر از $1$ باقی مانده باشد، همان یک عامل اول است.

#### پیچیدگی زمانی

اگر ورودی اولیه $N$ باشد، حداکثر $\sqrt N$ عدد را امتحان می‌کنیم. هر تقسیم موفق عدد را دست‌کم نصف می‌کند، پس **در کل** حداکثر $\log_2 N$ بار تقسیم موفق داریم. بنابراین زمان $O(\sqrt N)$ و حافظه‌ی کمکی، بدون احتساب حداکثر $O(\log N)$ عضو خروجی، $O(1)$ است.

!!! tip "اگر تعداد پرسش‌ها زیاد باشد چه؟"
    برای تجزیه‌ی یک عدد این روش مناسب است. در درس [غربال](/Level2/sieve/) می‌بینیم چطور با یک بار پیش‌پردازش می‌توان اعداد زیادی را سریع‌تر تجزیه کرد.

### منابع بیشتر

+ [Primality Tests](https://cp-algorithms.com/algebra/primality_tests.html)
+ [Divisor function](https://en.wikipedia.org/wiki/Divisor_function)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Almost Prime](https://codeforces.com/contest/26/problem/A){:target="_blank"}|900|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Counting Divisors](https://cses.fi/alon/task/1713){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Digits In Multiplication](https://atcoder.jp/contests/abc057/tasks/abc057_c){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Common Divisors](https://cses.fi/problemset/task/1081){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Sum of Divisors](https://cses.fi/problemset/task/1082){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Number With The Given Amount Of Divisors](https://codeforces.com/contest/27/problem/E){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[تعداد مقسوم علیه ها و تشخیص اول بودن یک عدد](/Level2/divisors_prime){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
