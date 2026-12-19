--- 
hide:
  - footer
comments: true
---
# بزرگ ترین مقسوم علیه مشترک (ب.م.م)

## توضیحات 
بزرگ‌ترین مقسوم‌علیه مشترک (GCD) دو عدد $A$ و $B$، بزرگ‌ترین عددی است که هر دوی آن‌ها بر آن بخش‌پذیر باشند و آن را با $\gcd(A, B)$ نشان می‌دهیم. الگوریتم اقلیدس یکی از قدیمی‌ترین و ساده‌ترین روش‌ها برای پیدا کردن ب.م.م دو عدد است که در این بخش با آن آشنا می‌شویم.

در این درس $A,B$ نامنفی‌اند. اگر یکی صفر باشد، ب.م.م همان عدد دیگر است. برای دو صفر، به قرارداد ب.م.م را صفر می‌گیریم؛ این حالت از تعریف «بزرگ‌ترین مقسوم‌علیه» به دست نمی‌آید.

### الگوریتم اقلیدس

فرض کنید دو عدد $A$ و $B$ داده شده‌اند و بدون کاستن از کلیت مسئله $A \geq B$ است. برای $B>0$ ایده‌ی اصلی این است که ب.م.م $A$ و $B$ با ب.م.م $B$ و باقی‌مانده‌ی تقسیم $A$ بر $B$ برابر است:

$$\gcd(A, B) = \gcd(B, A \bmod B)$$

این کار را آن‌قدر ادامه می‌دهیم تا یکی از دو عدد صفر شود. در این لحظه عدد دیگر همان ب.م.م است، چون $\gcd(x, 0) = x$.

??? success "اثبات"
    اگر $A = qB + r$ باشد، هر عددی که $A$ و $B$ را بشمارد، $r = A - qB$ را هم می‌شمارد و هر عددی که $B$ و $r$ را بشمارد، $A = qB + r$ را هم می‌شمارد. پس مجموعه‌ی مقسوم‌علیه‌های مشترک $(A, B)$ و $(B, r)$ یکی است و در نتیجه بزرگ‌ترین عضو این دو مجموعه هم یکی است.

### کد

الگوریتم را می‌توان هم به صورت بازگشتی و هم غیربازگشتی پیاده کرد.

#### روش بازگشتی

```cpp linenums="1"

int gcd(int a, int b) {
    if (b == 0)
        return a;
    return gcd(b, a % b);
}
```

#### روش غیربازگشتی

```cpp linenums="1"

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}
```

#### تابع آماده‌ی <span dir="ltr">C++</span>

از استاندارد <span dir="ltr">C++17</span> به بعد، تابع `#!cpp std::gcd` در `#!cpp <numeric>` در دسترس است. `#!cpp __gcd` که گاهی در کدها می‌بینید مخصوص GNU است.

```cpp linenums="1"

int main() {
    int A, B;
    cin >> A >> B;
    cout << std::gcd(A, B) << endl;
}
```

### پیچیدگی زمانی

برای دو ورودی مثبت، پیچیدگی زمانی الگوریتم اقلیدس $O(\log(\min(A, B)))$ است. دلیل آن این است که در هر دو مرحله، عدد بزرگ‌تر حداقل نصف می‌شود.

??? success "اثبات"
    فرض کنید $B \leq A$ باشد (اگر این‌طور نباشد، بعد از یک مرحله جای دو عدد عوض می‌شود). می‌خواهیم نشان دهیم $A \bmod B \leq \frac{A}{2}$ است. دو حالت داریم:

    1. اگر $A \geq 2B$ باشد، چون باقی‌مانده همیشه از $B$ کوچک‌تر است، داریم $A \bmod B < B \leq \frac{A}{2}$.
    2. اگر $A < 2B$ باشد، باقی‌مانده برابر $A - B$ است و چون $B > \frac{A}{2}$، داریم $A - B < \frac{A}{2}$.

    پس بعد از هر دو مرحله، عدد بزرگ‌تر حداقل نصف می‌شود و تعداد مراحل از $O(\log(\min(A, B)))$ است.

### کاربرد ها

#### کوچک‌ترین مضرب مشترک

اگر یکی از دو عدد صفر باشد، ک.م.م را صفر می‌گیریم و سراغ تقسیم نمی‌رویم. برای دو عدد مثبت با داشتن ب.م.م، می‌توان کوچک‌ترین مضرب مشترک (LCM) دو عدد را هم به دست آورد:

$$\text{lcm}(A, B) = \frac{A \times B}{\gcd(A, B)}$$

!!! warning ""
    برای جلوگیری از سرریز (overflow)، بهتر است ابتدا $A$ را بر $\gcd(A, B)$ تقسیم کنید و سپس در $B$ ضرب کنید. خود جواب هم باید در نوع انتخابی جا شود؛ برای دو ورودی `#!cpp int` از `#!cpp 1LL * (A / std::gcd(A, B)) * B` استفاده کنید.

#### مثال

برای $A = 48$ و $B = 18$ مراحل الگوریتم به شکل زیر است:

1. $48 \bmod 18 = 12$
2. $18 \bmod 12 = 6$
3. $12 \bmod 6 = 0$

پس $\gcd(48, 18) = 6$. به همین ترتیب برای $A = 103$ و $B = 101$:

1. $103 \bmod 101 = 2$
2. $101 \bmod 2 = 1$
3. $2 \bmod 1 = 0$

پس $\gcd(103, 101) = 1$؛ یعنی این دو عدد نسبت به هم اول‌اند.

### منابع بیشتر

+ [Euclidean algorithm](https://cp-algorithms.com/algebra/euclid-algorithm.html)
+ [الگوریتم اقلیدس در ویکی‌پدیا](https://fa.wikipedia.org/wiki/%D8%A7%D9%84%DA%AF%D9%88%D8%B1%DB%8C%D8%AA%D9%85_%D8%A7%D9%82%D9%84%DB%8C%D8%AF%D8%B3)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Maximum GCD](https://codeforces.com/contest/1370/problem/A){:target="_blank"}|800|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Two Divisors](https://codeforces.com/contest/1916/problem/B){:target="_blank"}|1000|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[GCD on Blackboard](https://atcoder.jp/contests/abc125/tasks/abc125_c){:target="_blank"}|1100|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Big Vova](https://codeforces.com/contest/1407/problem/B){:target="_blank"}|1300|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Modified GCD](https://codeforces.com/contest/75/problem/C){:target="_blank"}|1600|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Enlarge GCD](https://codeforces.com/contest/1034/problem/A){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Line](https://codeforces.com/contest/7/problem/C){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Count GCD](https://codeforces.com/contest/1750/problem/D){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[GCD Counting](https://codeforces.com/contest/990/problem/G){:target="_blank"}|2400|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Ehab and the Expected GCD Problem](https://codeforces.com/contest/1174/problem/E){:target="_blank"}|2500|<details> <summary>Spoiler</summary> <ul><li>[بزرگ ترین مقسوم علیه مشترک (ب.م.م)](/Level2/gcd){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
