--- 
hide:
  - footer
comments: true
---
# قضیه کوچک فرما و وارون ضربی

## توضیحات 
در این بخش با [قضیه‌ی کوچک فرما](https://fa.wikipedia.org/wiki/%D9%82%D8%B6%DB%8C%D9%87_%DA%A9%D9%88%DA%86%DA%A9_%D9%81%D8%B1%D9%85%D8%A7) و یکی از مهم‌ترین کاربردهای آن، یعنی محاسبه‌ی وارون ضربی و تقسیم به پیمانه‌ی یک عدد اول، آشنا می‌شویم.

### قضیه‌ی کوچک فرما

اگر $p$ عددی اول و $a$ عددی صحیح باشد که بر $p$ بخش‌پذیر نیست، آنگاه:

$$a^{p-1} \equiv 1 \pmod{p}$$

این قضیه را به شکل $a^p \equiv a \pmod{p}$ هم بیان می‌کنند که در این حالت برای هر $a$ صحیح برقرار است.

??? success "اثبات"
    اعداد $1,2,\dots,p-1$ را در $a$ ضرب کنید و باقی‌مانده‌ها را بر $p$ بنویسید. مثلا برای $p=5$ و $a=3$ به ترتیب $3,1,4,2$ به دست می‌آید. می‌بینید که همان عددهای قبلی‌اند، فقط ترتیبشان عوض شده است.

    هیچ باقی‌مانده‌ای صفر نیست، چون $p$ اول است و هیچ‌کدام از دو عامل را نمی‌شمارد. اگر دو عدد متفاوت $x,y$ باقی‌مانده‌ی یکسان بدهند، $p$ باید $a(x-y)$ و در نتیجه $x-y$ را بشمارد؛ ولی قدر مطلق این اختلاف بین $1$ و $p-2$ است. پس هر کدام از $p-1$ باقی‌مانده‌ی ناصفر دقیقا یک بار آمده‌اند.

    حالا حاصل‌ضرب دو فهرست را مقایسه می‌کنیم. اگر $P=1\times2\times\dots\times(p-1)$ باشد، داریم $a^{p-1}P\equiv P\pmod p$. پس $p$ حاصل‌ضرب $(a^{p-1}-1)P$ را می‌شمارد و چون هیچ عامل $P$ مضرب $p$ نیست، باید $a^{p-1}-1$ را بشمارد.

!!! tip "کوچک کردن توان"
    اگر $mod$ عددی اول مانند $p$ باشد و $a$ بر $p$ بخش‌پذیر نباشد، طبق قضیه‌ی بالا داریم $a^{p-1} \equiv 1 \pmod p$. پس توان‌ها به پیمانه‌ی $p - 1$ تکرار می‌شوند و می‌توان نوشت

    $$a^x \equiv a^{x \bmod (p-1)} \pmod p$$

    این نکته وقتی به کار می‌آید که خود $x$ در `#!cpp long long` جا نشود؛ مثلا $x$ یک عدد خیلی بزرگ به صورت رشته باشد یا خودش حاصل یک توان مانند $b^c$ باشد. در این حالت کافی است $x$ را به پیمانه‌ی $p - 1$ حساب کنیم (نه $p$!) و سپس توان دودویی را اجرا کنیم.

### وارون ضربی

وارون ضربی عدد $a$ به پیمانه‌ی $p$ که آن را با $a^{-1}$ نشان می‌دهیم، عددی است که اگر در $a$ ضرب شود، حاصل به پیمانه‌ی $p$ برابر $1$ شود:

$$a \times a^{-1} \equiv 1 \pmod{p}$$

می‌توان ثابت کرد که $a$ دقیقا زمانی وارون ضربی دارد که $a$ و $p$ نسبت به هم اول باشند. اگر $p$ اول باشد و $a$ بر آن بخش‌پذیر نباشد، طبق قضیه‌ی کوچک فرما $a^{p-1} \equiv 1 \pmod{p}$ است و چون $a^{p-1} = a \times a^{p-2}$، داریم:

$$a \times a^{p-2} \equiv 1 \pmod{p}$$

پس وارون ضربی $a$ به پیمانه‌ی $p$ برابر $a^{p-2}$ است و می‌توانیم آن را با [توان دودویی](/Level2/power/) در $O(\log p)$ حساب کنیم.

!!! warning ""
    اگر $a$ مضرب $p$ باشد وارون ندارد؛ حاصل ضرب صفر در هر عددی صفر است. این حالت را **پیش از توان‌رسانی** جدا می‌کنیم. مثلا برای $p=2$ توان $p-2$ صفر است و تابع توان حتی برای پایه‌ی صفر هم $1$ می‌دهد؛ این عدد وارون صفر نیست.

### کد

در هر دو پیاده‌سازی زیر فرض می‌کنیم $p$ اول و حداکثر $10^9+7$ است تا ضرب دو باقی‌مانده در `#!cpp long long` جا شود. اول $a$ را به بازه‌ی $[0,p-1]$ می‌بریم تا ضرب اول هم سرریز نکند. اگر وارونی وجود نداشته باشد $-1$ برمی‌گردانیم؛ این مقدار را نباید در محاسبه‌ی تقسیم به کار برد. دو روش جایگزین یکدیگرند.

#### روش بازگشتی

```cpp linenums="1"

long long power(long long a, long long b, long long p) {
    if (b == 0) return 1;
    long long res = power(a * a % p, b / 2, p);
    if (b % 2) res = res * a % p;
    return res;
}

long long inverse(long long a, long long p) {
    a %= p;
    if (a < 0) a += p;
    if (a == 0) return -1;
    return power(a, p - 2, p);
}
```

#### روش غیربازگشتی

```cpp linenums="1"

long long inverse(long long a, long long p) {
    a %= p;
    if (a < 0) a += p;
    if (a == 0) return -1;
    long long res = 1, b = p - 2;
    while (b) {
        if (b % 2) res = res * a % p;
        a = a * a % p;
        b /= 2;
    }
    return res;
}
```

### تقسیم به پیمانه‌ی $p$

برای $p$ اول و $y$ غیرمضرب $p$، برای محاسبه‌ی $\frac{x}{y}$ به پیمانه‌ی $p$ کافی است $x$ را در وارون ضربی $y$ ضرب کنیم:

$$\frac{x}{y} \equiv x \times y^{-1} \equiv x \times y^{p-2} \pmod{p}$$

??? success "مثال"
    می‌خواهیم $\frac{10}{2}$ را به پیمانه‌ی $7$ حساب کنیم:

    $$\frac{10}{2} \equiv 10 \times 2^{5} \equiv 320 \equiv 5 \pmod{7}$$

!!! warning ""
    شرط تقسیم به پیمانه‌ی $m>1$ این است که $\gcd(y,m)=1$ باشد. فقط فرمول توان $p-2$ به اول بودن پیمانه نیاز دارد. مثلا به پیمانه‌ی $8$، وارون $3$ خود $3$ است چون $9$ باقی‌مانده‌ی $1$ دارد، ولی $3^6$ باقی‌مانده‌ی $1$ می‌دهد، نه $3$. برای این حالت می‌توانید به [قضیه‌ی اویلر](/Level2/Euler'sTotientFunction/) برگردید.

### منابع بیشتر

+ [Modular Inverse](https://cp-algorithms.com/algebra/module-inverse.html)
+ [قضیه‌ی کوچک فرما در ویکی‌پدیا](https://fa.wikipedia.org/wiki/%D9%82%D8%B6%DB%8C%D9%87_%DA%A9%D9%88%DA%86%DA%A9_%D9%81%D8%B1%D9%85%D8%A7)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Modular Inverse](https://www.geeksforgeeks.org/problems/modular-multiplicative-inverse-1587115620/1){:target="_blank"}|1200|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-gfg: [GeeksForGeeks](https://www.geeksforgeeks.org/){:target="_blank"}|
|[Exponentiation 2](https://cses.fi/ckvo8q5wh/task/1712){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Two Arrays](https://codeforces.com/problemset/problem/1288/C){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Wet Shark and Flowers](https://codeforces.com/contest/621/problem/C){:target="_blank"}|1700|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Beautiful Numbers](https://codeforces.com/problemset/problem/300/C){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Inversion Expectation](https://codeforces.com/problemset/problem/1096/F){:target="_blank"}|2300|<details> <summary>Spoiler</summary> <ul><li>[قضیه کوچک فرما و وارون ضربی](/Level2/fermat){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
