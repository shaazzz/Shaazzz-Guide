--- 
hide:
  - footer
comments: true
---
# محاسبه توان پیمانه دار

## توضیحات 
در بسیاری از مسائل، مخصوصا مسائل شمارشی، نیاز داریم توان یک عدد را سریع حساب کنیم. در این بخش الگوریتمی ارائه می‌دهیم که $a^x$ را در $O(\log x)$ محاسبه می‌کند. معمولا چون این عدد خیلی بزرگ می‌شود، باقی‌مانده‌ی آن را بر یک عدد ثابت مانند $mod$ می‌خواهند.

فرض می‌کنیم $x$ نامنفی است و برای توان صفر، جواب را $1$ می‌گیریم. اگر هر کدام از دو عامل را با باقی‌مانده‌اش جایگزین کنیم، حاصل‌ضرب فقط به اندازه‌ی مضربی از پیمانه تغییر می‌کند. پس **قبل** از اولین ضرب هم پایه را کوچک می‌کنیم تا سرریز نشود. برای پایه‌ی منفی، `#!cpp %` ممکن است منفی شود؛ با اضافه کردن پیمانه و یک بار دیگر باقی‌مانده گرفتن، عددی بین صفر و $mod-1$ به دست می‌آید.

### راه حل ساده

ساده‌ترین راه برای محاسبه‌ی $a^x$ این است که $x$ بار ضرب انجام دهیم و بعد از هر ضرب، باقی‌مانده را بر $mod$ بگیریم.

```cpp linenums="1"

long long a, x, mod = 1e9 + 7;

int main() {
    cin >> a >> x;
    a = (a % mod + mod) % mod;

    long long res = 1;
    for (long long i = 0; i < x; i++) {
        res *= a;
        res %= mod;
    }

    cout << res << endl;
}
```

پیچیدگی زمانی این روش $O(x)$ است که برای $x$های بزرگ (مثلا $10^{18}$) اصلا قابل استفاده نیست.

### مسئله

می‌خواهیم باقی‌مانده‌ی $a^x$ بر $mod$ را در $O(\log x)$ حساب کنیم.

### راه حل

فرض کنید $x$ زوج است و جواب را برای $a^{x/2}$ می‌دانیم و آن را $r$ می‌نامیم. در این صورت $a^x = r^2$ است. اگر $x$ فرد باشد و $r = a^{(x-1)/2}$ را بدانیم، جواب برابر $r^2 \times a$ است. پس می‌توانیم $a^x$ را به صورت [بازگشتی](/Level1/recursive/) حساب کنیم و در هر مرحله توان نصف می‌شود. به این روش توان دودویی (Binary Exponentiation) می‌گویند.

### کد

```cpp linenums="1"

long long A, X, mod = 1e9 + 7;

long long poww(long long a, long long x) {
    if (x == 0) return 1;

    long long r = poww((a * a) % mod, x / 2); // (1)!

    if (x % 2 == 1) return (r * a) % mod;
    return r;
}

int main() {
    cin >> A >> X;
    cout << poww((A % mod + mod) % mod, X) << endl; // (2)!
}
```

1. چون خود $a$ را به توان ۲ رساندیم، دیگر نیازی به محاسبه‌ی $r \times r$ نیست. همچنین `#!cpp x / 2` در <span dir="ltr">C++</span> خودبه‌خود کف تقسیم را حساب می‌کند.

2. قبل از شروع، $a$ را به پیمانه‌ی $mod$ می‌بریم؛ اگر $a$ خودش بزرگ باشد (مثلا تا $10^{18}$)، حاصل $a \times a$ در `#!cpp long long` جا نمی‌شود. برای پایه‌ی منفی هم همان روش ابتدای درس را به کار برده‌ایم.

### روش غیربازگشتی

می‌دانیم $a^{x+y} = a^x \times a^y$. پس می‌توانیم $x$ را در [مبنای ۲](/Level1/bitmask/) بنویسیم و به ازای هر بیت $i$ که در $x$ برابر ۱ است، مقدار $a^{2^i}$ را در جواب ضرب کنیم. مقدار $a^{2^i}$ هم به سادگی از $a^{2^{i-1}}$ به دست می‌آید:

$$a^{2^i} = a^{2^{i-1}} \times a^{2^{i-1}}$$

```cpp linenums="1"

long long A, X, mod = 1e9 + 7;

long long poww(long long a, long long x) {
    a = (a % mod + mod) % mod; // (3)!
    long long result = 1;
    while (x > 0) {
        if (x % 2 == 1) { // (1)!
            result = (result * a) % mod;
        }
        a = (a * a) % mod; // (2)!
        x /= 2;
    }
    return result;
}

int main() {
    cin >> A >> X;
    cout << poww(A, X) << endl;
}
```

1. بررسی می‌کنیم که بیت فعلی $x$ برابر ۱ است یا خیر.

2. در این خط $a$ از $a^{2^i}$ به $a^{2^{i+1}}$ تبدیل می‌شود.

3. همان کوچک کردن $a$ قبل از شروع، این بار داخل خود تابع.

!!! warning ""
    حاصل ضرب دو عدد کوچک‌تر از $10^9 + 7$ در `#!cpp int` جا نمی‌شود؛ حتما از `#!cpp long long` استفاده کنید.

### کاربرد ها

در [درس بعد](/Level2/fermat/) می‌بینیم که برای $mod>1$، تقسیم بر $a$ وقتی ممکن است که $\gcd(a,mod)=1$ باشد. برای پیمانه‌ی اول و پایه‌ای که مضرب آن نیست، می‌توانیم این تقسیم را به یک توان‌رسانی سریع تبدیل کنیم. در همان درس دلیلش را می‌بینیم.

### منابع بیشتر

+ [Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Exponentiation](https://cses.fi/problemset/task/1095){:target="_blank"}|1100|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Count Good Numbers](https://leetcode.com/problems/count-good-numbers/description/){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-leetcode: [LeetCode](https://leetcode.com/){:target="_blank"}|
|[Integer Sequence Fair](https://atcoder.jp/contests/abc228/tasks/abc228_e){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Parking Lot](https://codeforces.com/problemset/problem/630/I){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Primes and Multiplication](https://codeforces.com/contest/1228/problem/C){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Count Pairs](https://codeforces.com/contest/1188/problem/B){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[محاسبه توان پیمانه دار](/Level2/power){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
