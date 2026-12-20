--- 
hide:
  - footer
comments: true
---
# تابع فی اویلر

## توضیحات 
در بسیاری از مسائل نظریه‌ی اعداد نیاز داریم بدانیم چند عدد از $1$ تا $n$ نسبت به $n$ اول هستند. تابعی که این مقدار را می‌دهد، تابع فی اویلر (Euler's Totient Function) نام دارد و با $\phi(n)$ نشان داده می‌شود:

$$\phi(n) = \left|\{\, k \mid 1 \leq k \leq n,\ \gcd(k, n) = 1 \,\}\right|$$

برای مثال اعداد $1, 5, 7, 11$ نسبت به $12$ اول‌اند، پس $\phi(12) = 4$. همچنین برای هر عدد اول $p$ داریم $\phi(p) = p - 1$. این تابع در قضیه‌ی اویلر، توان‌رسانی پیمانه‌ای، رمزنگاری RSA و بسیاری از سوالات مسابقه‌ای کاربرد دارد. در این بخش سه روش برای محاسبه‌ی آن می‌بینیم.

### رابطه با مقسوم‌علیه‌ها

یکی از مهم‌ترین خواص تابع فی رابطه‌ی زیر است:

$$\sum_{d \mid n} \phi(d) = n$$

یعنی اگر مقدار فی تمام مقسوم‌علیه‌های $n$ را جمع کنیم، خود $n$ به دست می‌آید. از این رابطه یک فرمول بازگشتی هم نتیجه می‌شود:

$$\phi(n) = n - \sum_{d \mid n,\ d < n} \phi(d)$$

??? success "اثبات"
    اعداد $1$ تا $n$ را بر اساس مقدار $\gcd(x, n)$ دسته‌بندی می‌کنیم. اگر $\gcd(x, n) = d$ باشد، می‌توان نوشت $x = d \times y$ که در آن $\gcd(y, \frac{n}{d}) = 1$ است. برعکس، هر $y$ بین $1$ تا $\frac{n}{d}$ که نسبت به $\frac{n}{d}$ اول باشد، یک $x = d \times y$ با $\gcd(x, n) = d$ می‌سازد. پس تعداد اعضای دسته‌ی $d$ دقیقا $\phi(\frac{n}{d})$ است.

    هر عدد از $1$ تا $n$ دقیقا در یک دسته قرار می‌گیرد و وقتی $d$ روی مقسوم‌علیه‌های $n$ حرکت می‌کند، $\frac{n}{d}$ هم روی همه‌ی مقسوم‌علیه‌های $n$ حرکت می‌کند. بنابراین:

    $$\sum_{d \mid n} \phi\left(\frac{n}{d}\right) = \sum_{d \mid n} \phi(d) = n$$

#### کد

از رابطه‌ی بازگشتی بالا استفاده می‌کنیم و مانند درس [توابع بازگشتی](/Level1/recursive/) جواب هر ورودی را ذخیره می‌کنیم تا دوباره آن را حساب نکنیم. در این‌جا فقط جواب اعدادی را که واقعا به آن‌ها می‌رسیم در یک [مپ](/Level2/ds_basic/) نگه می‌داریم.

```cpp linenums="1"

map<int, int> memo;

int phi(int n) {
    if (n == 1)
        return 1;
    if (memo.count(n))
        return memo[n];

    int ans = n;
    for (int i = 1; 1LL * i * i <= n; i++) {
        if (n % i == 0) {
            int d1 = i, d2 = n / i;
            if (d1 < n)
                ans -= phi(d1);
            if (d2 != d1 && d2 < n)
                ans -= phi(d2);
        }
    }
    return memo[n] = ans;
}
```

#### پیچیدگی زمانی

اگر $d(n)$ تعداد مقسوم‌علیه‌های $n$ باشد، حداکثر $d(n)$ جواب متفاوت ذخیره می‌کنیم؛ چون هر مقسوم‌علیه یک مقسوم‌علیه $n$، خودش هم $n$ را می‌شمارد. هر بار که جواب جدیدی می‌سازیم، حداکثر $\sqrt n$ عدد را بررسی می‌کنیم. در هر مرحله حداکثر دو بار به جواب‌های کوچک‌تر سر می‌زنیم و جستجو در مپ $O(\log(d(n)+1))$ زمان می‌برد. پس یک کران بالا برای زمان کل $O(d(n)\sqrt n\log(d(n)+1))$ است. این روش بیشتر برای درک رابطه‌ی ریاضی مفید است و در عمل از روش‌های بعدی استفاده می‌کنیم.

### فرمول مستقیم با عوامل اول

اگر تجزیه‌ی $n$ به عوامل اول به شکل $n = p_1^{a_1} p_2^{a_2} \dots p_k^{a_k}$ باشد، آنگاه:

$$\phi(n) = n \prod_{i=1}^{k} \left(1 - \frac{1}{p_i}\right)$$

دقت کنید که هر عامل اول متمایز فقط یک ضریب دارد؛ توان‌ها در خود $n$ لحاظ شده‌اند. برای مثال $12 = 2^2 \times 3$ است، پس:

$$\phi(12) = 12 \times \left(1 - \frac{1}{2}\right) \times \left(1 - \frac{1}{3}\right) = 12 \times \frac{1}{2} \times \frac{2}{3} = 4$$

??? success "اثبات"
    ابتدا $n = p^a$ را در نظر بگیرید. اعدادی از $1$ تا $n$ که نسبت به $n$ اول نیستند، دقیقا مضارب $p$ هستند که تعدادشان $\frac{n}{p}$ است. پس:

    $$\phi(p^a) = n - \frac{n}{p} = n \left(1 - \frac{1}{p}\right)$$

    حال فرض کنید عامل‌های اول را یکی‌یکی در نظر می‌گیریم و هر بار مضارب عامل جدید $p$ را از بین اعداد باقی‌مانده کنار می‌گذاریم. چرا دقیقا $\frac{1}{p}$ آن‌ها حذف می‌شوند؟

    $m$ را حاصل‌ضرب عامل‌های اول متمایزی بگیرید که تا این‌جا بررسی کرده‌ایم (ابتدا $1$). چون $mp$ مقسوم‌علیه $n$ است، اعداد $1$ تا $n$ را به قطعه‌هایی به طول $mp$ تقسیم می‌کنیم. مثلا برای $n=12$، بعد از حذف مضارب $2$ و هنگام بررسی $3$، دو قطعه‌ی شش‌تایی داریم. در قطعه‌ی اول، از $1,3,5$ فقط $3$ را حذف می‌کنیم و $2,4,6$ قبلا حذف شده‌اند.

    در هر قطعه، به ازای هر کدام از $m$ عدد ابتدایی قطعه مثل $x$، دسته‌ی $x,x+m,\dots,x+(p-1)m$ را بسازید. اعضای این دسته یا همه قبلا حذف شده‌اند یا هیچ‌کدام، چون اختلافشان مضرب همه‌ی عامل‌های قبلی است. از طرفی باقی‌مانده‌هایشان بر $p$ متفاوت‌اند: اگر دو تا برابر باشند، $p$ باید اختلاف شماره‌هایشان را بشمارد، چون $m$ را نمی‌شمارد. این اختلاف بین $1$ و $p-1$ است، پس چنین چیزی ممکن نیست. بنابراین از هر دسته‌ی باقی‌مانده دقیقا یک عضو حذف می‌شود.

به زبان ساده‌تر: به ازای هر عامل اول $p$ از $n$، باید مقدار فعلی جواب را به اندازه‌ی $\frac{1}{p}$ آن کم کنیم.

#### کد

عوامل اول $n$ را مانند [تجزیه‌ی اعداد](/Level2/divisors_prime/) پیدا می‌کنیم و هر بار که عامل اول جدیدی دیدیم، اثر آن را روی جواب اعمال می‌کنیم.

```cpp linenums="1"

int phi(int n) {
    int result = n;
    for (int p = 2; 1LL * p * p <= n; p++) {
        if (n % p == 0) {
            while (n % p == 0) // (1)!
                n /= p;
            result -= result / p; // (2)!
        }
    }
    if (n > 1) // (3)!
        result -= result / n;
    return result;
}
```

1. همه‌ی توان‌های $p$ را از $n$ حذف می‌کنیم تا هر عامل اول فقط یک بار اثر بگذارد.

2. معادل ضرب کردن جواب در $(1 - \frac{1}{p})$ است.

3. باقی‌مانده‌ی بزرگ‌تر از یک اول است؛ وگرنه عاملی حداکثر برابر ریشه‌ی خودش داشت که در حلقه حذف شده بود.

#### پیچیدگی زمانی

مانند تجزیه‌ی ساده، فقط تا $\sqrt{n}$ پیمایش می‌کنیم و پیچیدگی $O(\sqrt{n})$ است. این رایج‌ترین روش برای محاسبه‌ی فی یک عدد است.

### محاسبه برای همه‌ی اعداد تا $N$

گاهی به جای یک عدد، مقدار $\phi(1), \phi(2), \dots, \phi(N)$ را برای همه‌ی اعداد تا $N$ لازم داریم. اجرای روش قبل برای تک‌تک اعداد $O(N \sqrt{N})$ می‌شود که کند است. به جای آن از ایده‌ی [غربال اراتستن](/Level2/sieve/) استفاده می‌کنیم:

1. ابتدا برای هر $i$ قرار می‌دهیم $\phi(i) = i$.
2. از $p=2$ شروع می‌کنیم و اعداد را به ترتیب می‌بینیم. اگر $\phi(p) = p$ هنوز تغییر نکرده باشد، یعنی $p$ اول است.
3. برای هر عدد اول $p$، روی همه‌ی مضارب آن مانند $j$ حرکت می‌کنیم و قرار می‌دهیم $\phi(j) = \phi(j) - \frac{\phi(j)}{p}$.

مرحله‌ی سوم دقیقا همان اعمال ضریب $(1 - \frac{1}{p})$ در فرمول مستقیم است و چون هر عامل اول $j$ دقیقا یک بار به آن می‌رسد، در پایان $\phi(j)$ درست محاسبه شده است.

#### کد

```cpp linenums="1"

vector<int> phiSieve(int n) {
    vector<int> phi(n + 1);
    for (int i = 0; i <= n; i++)
        phi[i] = i;

    for (int p = 2; p <= n; p++) {
        if (phi[p] == p) { // (1)!
            for (int j = p; j <= n; j += p)
                phi[j] -= phi[j] / p;
        }
    }
    return phi;
}
```

1. اگر تا این‌جا هیچ عامل اول کوچک‌تری به $p$ نرسیده باشد، $p$ خودش اول است.

#### پیچیدگی زمانی

درست مانند غربال اراتستن، تعداد عملیات‌ها برابر $\frac{N}{2} + \frac{N}{3} + \frac{N}{5} + \dots$ روی اعداد اول است که از $O(N \log \log N)$ است.

!!! tip "نکته"
    اگر فقط مقدار فی یک عدد را می‌خواهیم، روش $O(\sqrt{n})$ مناسب‌تر است؛ اما اگر مقدار فی اعداد زیادی تا یک کران مشخص لازم است، غربال انتخاب بهتری است.

### کاربرد ها

#### قضیه‌ی اویلر

در این قسمت فقط با صورت قضیه آشنا می‌شویم. علامت $a \equiv b \pmod n$ یعنی باقی‌مانده‌ی دو عدد بر $n$ یکسان است. معروف‌ترین کاربرد تابع فی، قضیه‌ی اویلر است که تعمیم [قضیه‌ی کوچک فرما](/Level2/fermat/) به پیمانه‌های غیر اول است. اگر $\gcd(a, n) = 1$ باشد:

$$a^{\phi(n)} \equiv 1 \pmod{n}$$

در دو درس بعد [توان پیمانه‌ای](/Level2/power/) و [وارون ضربی](/Level2/fermat/) را می‌بینیم. آن‌وقت می‌توانیم از همین رابطه برای $n>1$ و $\gcd(a,n)=1$ نتیجه بگیریم که $a^{\phi(n)-1}$ وارون $a$ است، چون ضرب آن در $a$ باقی‌مانده‌ی $1$ می‌دهد.

### منابع بیشتر

+ [Euler's totient function](https://cp-algorithms.com/algebra/phi-function.html)
+ [تابع فی اویلر در ویکی‌پدیا](https://fa.wikipedia.org/wiki/%D8%AA%D8%A7%D8%A8%D8%B9_%D9%81%DB%8C_%D8%A7%D9%88%DB%8C%D9%84%D8%B1)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Euler Totient Function](https://www.spoj.com/problems/ETF/){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[تابع فی اویلر](/Level2/Euler'sTotientFunction){:target="_blank"}</li></ul> </details>|:judge-spoj: [Spoj](https://spoj.com/){:target="_blank"}|
|[Same GCDs](https://codeforces.com/problemset/problem/1295/D){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[تابع فی اویلر](/Level2/Euler'sTotientFunction){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[GCD Extreme](https://www.spoj.com/problems/GCDEX/){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[تابع فی اویلر](/Level2/Euler'sTotientFunction){:target="_blank"}</li></ul> </details>|:judge-spoj: [Spoj](https://spoj.com/){:target="_blank"}|
|[Cowslip Collections](https://codeforces.com/problemset/problem/645/F){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[انتخاب و سوالات ترکیبیاتی](/Level2/combinatorics){:target="_blank"}</li> <li>[تابع فی اویلر](/Level2/Euler'sTotientFunction){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Power Tower](https://codeforces.com/problemset/problem/906/D){:target="_blank"}|2700|<details> <summary>Spoiler</summary> <ul><li>[تابع فی اویلر](/Level2/Euler'sTotientFunction){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
