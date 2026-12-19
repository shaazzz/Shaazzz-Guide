--- 
hide:
  - footer
comments: true
---
# غربال و تجزیه اعداد

## توضیحات 
غربال (Sieve) به دسته‌ای از الگوریتم‌ها گفته می‌شود که با یک بار پیش‌پردازش روی تمام اعداد بازه‌ی $[1, n]$، اطلاعاتی را برای هر عدد حساب می‌کنند؛ معمولا به این شکل که هنگام پردازش هر عدد، مضارب آن را به‌روز می‌کنیم. در این بخش ابتدا با معروف‌ترین غربال، یعنی غربال اراتستن، تمام اعداد اول تا $n$ را پیدا می‌کنیم و سپس می‌بینیم که با تغییر کوچکی در همین ایده می‌توان هر عدد را در زمان لگاریتمی به عوامل اولش تجزیه کرد.

### غربال اراتستن

#### مسئله

عدد طبیعی $n$ داده شده است و می‌خواهیم تمام اعداد اول کوچک‌تر یا مساوی $n$ را پیدا کنیم.

راه ساده این است که اول بودن هر عدد را جداگانه و مانند [درس مقسوم‌علیه‌ها](/Level2/divisors_prime/) در $O(\sqrt{x})$ بررسی کنیم. در این صورت تعداد کل عملیات‌ها $\sum_{i=1}^{n} \sqrt{i}$ یعنی از $O(n\sqrt{n})$ می‌شود که برای $n$های بزرگ مناسب نیست. می‌خواهیم همه‌ی اعداد اول را هم‌زمان و در زمانی بسیار کمتر پیدا کنیم.

#### راه حل

ایده‌ی غربال اراتستن (Sieve of Eratosthenes) این است که به جای بررسی تک‌تک اعداد، اعداد مرکب را حذف کنیم. آرایه‌ای مانند `#!cpp is_prime` می‌سازیم و در ابتدا فرض می‌کنیم همه‌ی اعداد اول‌اند؛ فقط $0$ و $1$ را از همان اول `#!cpp false` می‌کنیم.

حال اعداد را از کوچک به بزرگ می‌بینیم. اگر عدد $i$ قبلا مرکب علامت خورده باشد، از آن رد می‌شویم؛ در غیر این صورت $i$ اول است و تمام مضارب آن را مرکب علامت می‌زنیم. در پایان، خانه‌هایی که هنوز `#!cpp true` مانده‌اند دقیقا اعداد اول هستند.

نکته‌ی کوچکی که تعداد عملیات‌ها را کم می‌کند این است که لازم نیست حذف مضارب را از $2i$ شروع کنیم و می‌توان مستقیما از $i^2$ شروع کرد.

??? success "چرا می‌توان از $i^2$ شروع کرد؟"
    مضارب کوچک‌تر از $i^2$ یعنی $2i, 3i, \dots, (i-1)i$ هر کدام یک مقسوم‌علیه کوچک‌تر از $i$ دارند. چون اعداد را از کوچک به بزرگ پردازش می‌کنیم، آن مقسوم‌علیه‌ها قبلا دیده شده‌اند و این مضارب را حذف کرده‌اند. پس نیازی به پردازش دوباره‌ی آن‌ها نیست.

??? success "اثبات درستی الگوریتم"
    ابتدا نشان می‌دهیم هیچ عدد اولی حذف نمی‌شود: هنگام پردازش $i$ فقط مضارب آن (از $2i$ به بعد) را حذف می‌کنیم و هر کدام از این اعداد علاوه بر $1$ و خودش، مقسوم‌علیه $i$ را هم دارد؛ پس اول نیست.

    حال نشان می‌دهیم هر عدد مرکب حذف می‌شود: عدد مرکب $x$ حداقل یک عامل اول $p \leq \sqrt{x}$ دارد. وقتی به $p$ می‌رسیم، چون $p$ اول است و حذف نشده، تمام مضارب آن از جمله $x$ را حذف می‌کنیم.

    پس در پایان دقیقا اعداد اول باقی می‌مانند.

#### پیچیدگی زمانی

اگر $i$ اول باشد، حدود $\frac{n}{i}$ مضرب آن را حذف می‌کنیم. اگر فعلا فرض کنیم این کار را برای همه‌ی اعداد انجام می‌دهیم، تعداد کل عملیات‌ها برابر است با

$$\frac{n}{2} + \frac{n}{3} + \dots + \frac{n}{n} = n \left( \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n} \right)$$

عبارت داخل پرانتز مجموع سری هارمونیک است که از $O(\log n)$ است؛ پس الگوریتم از $O(n \log n)$ زمان می‌برد و حافظه‌ی آن یک آرایه به طول $n$ یعنی $O(n)$ است.

!!! tip "نکته"
    در عمل فقط اعداد اول مضارب خود را حذف می‌کنند و اعداد مرکب مستقیم از حلقه رد می‌شوند. به همین دلیل تحلیل دقیق‌تر این الگوریتم $O(n \log \log n)$ است. اثبات این نتیجه به مباحثی از نظریه‌ی اعداد نیاز دارد و معمولا همان کران $O(n \log n)$ برای ما کافی است.

#### کد

```cpp linenums="1"

const int MAXN = 1e6;

bool is_prime[MAXN + 5];

void sieve() {
    fill(is_prime, is_prime + MAXN + 1, true); // (1)!
    is_prime[0] = is_prime[1] = false;

    for (int i = 2; i * i <= MAXN; i++) { // (2)!
        if (!is_prime[i]) continue; // (3)!
        for (int j = i * i; j <= MAXN; j += i) // (4)!
            is_prime[j] = false;
    }
}
```

1. در ابتدا فرض می‌کنیم همه‌ی اعداد اول‌اند.

2. کافی است حلقه‌ی بیرونی تا $i^2 \leq MAXN$ ادامه پیدا کند، چون برای $i$های بزرگ‌تر اولین مضرب حذف‌نشده یعنی $i^2$ از بازه بیرون است.

3. اگر $i$ قبلا مرکب علامت خورده باشد، مضارب آن هم قبلا حذف شده‌اند.

4. مضارب $i$ را از $i^2$ به بعد مرکب علامت می‌زنیم.

!!! tip "کران و ظرفیت"
    در هر دو غربال، `#!cpp MAXN` بزرگ‌ترین عدد مجاز است. آرایه را با چند خانه‌ی اضافه می‌سازیم، ولی حلقه‌ها فقط تا خود کران پیش می‌روند.

اگر خود اعداد اول را هم لازم داشته باشیم، کافی است بعد از غربال یک بار روی آرایه حرکت کنیم:

```cpp linenums="1"

vector<int> primes;

for (int i = 2; i <= MAXN; i++)
    if (is_prime[i])
        primes.push_back(i);
```

!!! warning ""
    تعداد اعداد اول کوچک‌تر یا مساوی $10^6$ برابر $78498$ است؛ پس نگه داشتن لیست اعداد اول حافظه‌ی کمی می‌گیرد و در سوالات زیادی به کار می‌آید.

در [تجزیه‌ی یک عدد](/Level2/divisors_prime/) دیدیم که پیدا کردن عامل‌های اول $x$ از $O(\sqrt{x})$ زمان می‌برد. اگر $10^5$ عدد تا $10^6$ داشته باشیم، ممکن است حدود $10^8$ آزمون بخش‌پذیری انجام دهیم. آیا می‌توانیم هنگام غربال اطلاعاتی نگه داریم که این کار را برای همه‌ی پرسش‌ها ساده کند؟

### غربال کوچک‌ترین عامل اول

آرایه‌ای به نام `#!cpp spf` (مخفف Smallest Prime Factor) می‌سازیم که `#!cpp spf[x]` کوچک‌ترین عامل اول $x$ باشد. برای مثال:

| عدد | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|------|---|---|---|---|---|---|---|---|----|----|----|
| `spf` | 2 | 3 | 2 | 5 | 2 | 7 | 2 | 3 | 2 | 11 | 2 |

دقت کنید که اگر $x$ اول باشد، `#!cpp spf[x]` برابر خود $x$ است.

#### راه حل

الگوریتم تقریبا همان غربال اراتستن است. ابتدا همه‌ی خانه‌های `#!cpp spf` را صفر می‌گذاریم و اعداد را از کوچک به بزرگ می‌بینیم. اگر `#!cpp spf[i]` هنوز صفر باشد، یعنی هیچ عدد اول کوچک‌تری به $i$ نرسیده و $i$ اول است؛ در این صورت روی مضارب $i$ حرکت می‌کنیم و هر مضربی که هنوز `#!cpp spf` آن صفر است را برابر $i$ قرار می‌دهیم.

??? success "چرا اولین مقداری که در هر خانه می‌نویسیم، کوچک‌ترین عامل اول است؟"
    فرض کنید اولین عدد اولی که `#!cpp spf[x]` را پر می‌کند $p$ باشد. اگر $x$ عامل اول کوچک‌تری مانند $q < p$ داشت، چون اعداد را از کوچک به بزرگ پردازش می‌کنیم، $q$ زودتر از $p$ به $x$ می‌رسید و این خانه را پر می‌کرد. پس چنین $q$ای وجود ندارد و $p$ همان کوچک‌ترین عامل اول $x$ است. به همین دلیل هم بعد از پر شدن یک خانه دیگر آن را تغییر نمی‌دهیم.

#### کد

```cpp linenums="1"

const int MAXN = 1e6;

int spf[MAXN + 5];

void sieve_spf() {
    for (int i = 2; i <= MAXN; i++) {
        if (spf[i] != 0) // (1)!
            continue;
        for (int j = i; j <= MAXN; j += i) // (2)!
            if (spf[j] == 0)
                spf[j] = i;
    }
}
```

1. اگر کوچک‌ترین عامل اول $i$ قبلا مشخص شده باشد، $i$ مرکب است.

2. این بار باید از خود $i$ شروع کنیم تا `#!cpp spf[i] = i` هم ثبت شود.

#### پیچیدگی زمانی

ساختار الگوریتم همان غربال اراتستن است و تحلیل آن هم مشابه است: $O(n \log \log n)$ زمان و $O(n)$ حافظه.

### تجزیه با `spf`

!!! warning "پیش از اولین پرسش"
    یک بار `#!cpp sieve_spf()` را اجرا کنید. در هر دو تابع بعدی $1 \leq x \leq MAXN$ است. بدون این پیش‌پردازش، خانه‌های آرایه‌ی سراسری صفرند و ممکن است تقسیم بر صفر انجام دهیم.

حالا که `#!cpp spf` را داریم، تجزیه‌ی هر عدد خیلی ساده است: در هر مرحله `#!cpp spf[x]` را به جواب اضافه می‌کنیم و $x$ را بر آن تقسیم می‌کنیم، تا وقتی که $x$ برابر $1$ شود. برای مثال برای $180$ داریم $180 \rightarrow 90 \rightarrow 45 \rightarrow 15 \rightarrow 5 \rightarrow 1$ و عوامل $2, 2, 3, 3, 5$ به دست می‌آیند.

```cpp linenums="1"

vector<int> primeFactors(int x) {
    vector<int> factors;
    while (x > 1) {
        factors.push_back(spf[x]);
        x /= spf[x];
    }
    return factors;
}
```

??? success "پیچیدگی زمانی"
    اگر مقدار اولیه $x$ باشد، در هر مرحله عدد فعلی را بر عاملی دست‌کم برابر $2$ تقسیم می‌کنیم. پس بعد از $k$ مرحله، مقدار نهایی یعنی $1$ حداکثر $\frac{x}{2^k}$ است. بنابراین $2^k \leq x$ و $k \leq \lfloor\log_2 x\rfloor$؛ زمان هر تجزیه پس از پیش‌پردازش $O(1+\log x)$ است.

#### توان هر عامل اول

گاهی به جای لیست $2, 2, 3, 3, 5$ خروجی به شکل زوج‌های (عامل، توان) یعنی $(2, 2), (3, 2), (5, 1)$ را می‌خواهیم. چون عوامل به ترتیب صعودی تولید می‌شوند، کافی است تکرار هر عامل را بشماریم:

```cpp linenums="1"

vector<pair<int, int>> factorize(int x) {
    vector<pair<int, int>> factors;
    while (x > 1) {
        int p = spf[x], cnt = 0;
        while (x % p == 0) {
            x /= p;
            cnt++;
        }
        factors.push_back({p, cnt});
    }
    return factors;
}
```

!!! tip "کدام روش را انتخاب کنیم؟"
    + پیدا کردن تمام اعداد اول تا $n$: غربال اراتستن.
    + تجزیه‌ی یک یا چند عدد (یا اعداد بزرگ‌تر از حافظه‌ی غربال): بررسی مقسوم‌علیه‌ها تا $\sqrt{n}$.
    + تجزیه‌ی تعداد زیادی عدد با کران مشخص: پیش‌پردازش `#!cpp spf`.

### شمردن مقسوم‌علیه‌ها از روی تجزیه

حالا که می‌توانیم هر عدد را سریع تجزیه کنیم، ببینیم چه اطلاعاتی را می‌توان مستقیما از تجزیه به دست آورد، بدون این‌که دوباره روی مقسوم‌علیه‌ها حلقه بزنیم.

#### تعداد مقسوم‌علیه‌ها

فرض کنید $n = p_1^{a_1} \times p_2^{a_2} \times \dots \times p_k^{a_k}$ باشد. هر مقسوم‌علیه $n$ به شکل $p_1^{b_1} \times p_2^{b_2} \times \dots \times p_k^{b_k}$ است که در آن $0 \leq b_i \leq a_i$. پس برای توان $p_i$ دقیقا $a_i + 1$ انتخاب داریم و انتخاب‌ها از هم مستقل‌اند؛ در نتیجه

$$d(n) = (a_1 + 1)(a_2 + 1) \dots (a_k + 1)$$

برای مثال $180 = 2^2 \times 3^2 \times 5$ دارای $(2+1)(2+1)(1+1) = 18$ مقسوم‌علیه است.

??? success "چرا هر مقسوم‌علیه به این شکل است؟"
    اگر $d$ مقسوم‌علیه $n$ باشد، هر عامل اول $d$ باید عامل اول $n$ هم باشد (در غیر این صورت $d$ بر عددی بخش‌پذیر است که $n$ نیست). همچنین توان هر $p_i$ در $d$ نمی‌تواند از توان آن در $n$ بیشتر شود. برعکس، هر عددی به این شکل با $b_i \leq a_i$ به روشنی $n$ را می‌شمارد. پس مقسوم‌علیه‌های $n$ دقیقا همین اعداد هستند و به دلیل یکتایی تجزیه، دو انتخاب متفاوت از $b_i$ها دو مقسوم‌علیه متفاوت می‌دهند.

#### مجموع مقسوم‌علیه‌ها

با همان استدلال، اگر عبارت

$$(1 + p_1 + p_1^2 + \dots + p_1^{a_1})(1 + p_2 + \dots + p_2^{a_2}) \dots (1 + p_k + \dots + p_k^{a_k})$$

را باز کنیم، هر جمله‌ی حاصل دقیقا یک مقسوم‌علیه $n$ است و هر مقسوم‌علیه دقیقا یک بار ظاهر می‌شود. پس این عبارت مجموع مقسوم‌علیه‌ها یعنی $\sigma(n)$ است. برای مثال $\sigma(12) = (1 + 2 + 4)(1 + 3) = 28$ که با $1 + 2 + 3 + 4 + 6 + 12$ برابر است.

#### کد

```cpp linenums="1"

long long count_divisors(int x) {
    long long res = 1;
    for (auto [p, cnt] : factorize(x)) // (1)!
        res *= cnt + 1;
    return res;
}

long long sum_divisors(int x) {
    long long res = 1;
    for (auto [p, cnt] : factorize(x)) {
        long long term = 0, pw = 1;
        for (int i = 0; i <= cnt; i++) { // (2)!
            term += pw;
            pw *= p;
        }
        res *= term;
    }
    return res;
}
```

1. از تابع `#!cpp factorize` استفاده می‌کنیم که زوج‌های (عامل، توان) را برمی‌گرداند.

2. جمع $1 + p + p^2 + \dots + p^{cnt}$ را حساب می‌کنیم.

به کمک `#!cpp spf` هر دو تابع در $O(\log x)$ اجرا می‌شوند، در حالی که روش [درس مقسوم‌علیه‌ها](/Level2/divisors_prime/) برای هر عدد $O(\sqrt{x})$ زمان می‌برد.

#### ساختن تمام مقسوم‌علیه‌ها

اگر خود مقسوم‌علیه‌ها را بخواهیم، می‌توانیم آن‌ها را از روی تجزیه بسازیم: از لیست $\{1\}$ شروع می‌کنیم و برای هر عامل اول $p$ با توان $a$، هر عضو لیست را در $p, p^2, \dots, p^a$ ضرب می‌کنیم و به لیست اضافه می‌کنیم.

```cpp linenums="1"

vector<long long> all_divisors(int x) {
    vector<long long> divs = {1};
    for (auto [p, cnt] : factorize(x)) {
        int sz = divs.size(); // (1)!
        long long pw = 1;
        for (int i = 1; i <= cnt; i++) {
            pw *= p;
            for (int j = 0; j < sz; j++)
                divs.push_back(divs[j] * pw);
        }
    }
    return divs;
}
```

1. اندازه‌ی لیست را قبل از اضافه کردن اعضای جدید ذخیره می‌کنیم تا فقط مقسوم‌علیه‌های قبلی را در توان‌های $p$ ضرب کنیم.

این روش دقیقا $d(x)$ عضو تولید می‌کند، پس زمان آن $O(d(x))$ پس از به دست آوردن تجزیه است. فقط دقت کنید که خروجی مرتب نیست و اگر ترتیب لازم بود باید آن را `#!cpp sort` کنید.

!!! tip "نکته"
    تعداد مقسوم‌علیه‌ها خیلی کمتر از آن چیزی است که به نظر می‌رسد: بیشترین $d(n)$ برای $n \leq 10^6$ برابر $240$ و برای $n \leq 10^9$ برابر $1344$ است. پس اگر الگوریتمی برای هر عدد روی تمام مقسوم‌علیه‌هایش حلقه بزند، معمولا به اندازه‌ی کافی سریع است.

### منابع بیشتر

+ [Sieve of Eratosthenes](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html)
+ [Integer Factorization](https://cp-algorithms.com/algebra/factorization.html)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[2017-like Number](https://atcoder.jp/contests/abc084/tasks/abc084_d){:target="_blank"}|1100|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Not Divisible](https://atcoder.jp/contests/abc170/tasks/abc170_d){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Sherlock and his girlfriend](https://codeforces.com/contest/776/problem/B){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[T-prime](https://codeforces.com/problemset/problem/230/B){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Div Game](https://atcoder.jp/contests/abc169/tasks/abc169_d){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Prime Generator](https://www.spoj.com/problems/PRIME1/){:target="_blank"}|1400|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-spoj: [Spoj](https://spoj.com/){:target="_blank"}|
|[Bear and Prime Numbers](https://codeforces.com/contest/385/problem/C){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Counting Factorizations](https://codeforces.com/contest/1794/problem/D){:target="_blank"}|1900|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Prime Gift](https://codeforces.com/contest/912/problem/E){:target="_blank"}|2400|<details> <summary>Spoiler</summary> <ul><li>[غربال و تجزیه اعداد](/Level2/sieve){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
