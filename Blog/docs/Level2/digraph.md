--- 
hide:
  - footer
comments: true
---
# گراف جهتدار (Digraph)

## توضیحات 
تا این‌جا همه‌ی گراف‌هایی که دیدیم بدون جهت بودند؛ یعنی اگر بین $u$ و $v$ یالی بود، هم از $u$ به $v$ می‌شد رفت و هم برعکس. اما در خیلی از مسائل، ارتباط بین دو راس یک‌طرفه است. به چنین گرافی گراف جهت‌دار (Directed Graph) می‌گوییم. در گراف جهت‌دار هر یال یک جهت مشخص دارد؛ یال $u \rightarrow v$ فقط اجازه‌ی حرکت از $u$ به $v$ را می‌دهد و اگر بخواهیم در هر دو جهت حرکت کنیم، باید دو یال جداگانه‌ی $u \rightarrow v$ و $v \rightarrow u$ داشته باشیم. پس مهم‌ترین تفاوت این است که در گراف جهت‌دار، ترتیب دو سر یال اهمیت دارد.

![یال جهت‌دار در مقابل یال بدون جهت](../assets/images/level2/digraph_directed_vs_undirected.svg){ .figure width="420" }

### درجه‌ی ورودی و خروجی

در گراف بدون جهت فقط درجه‌ی راس را داشتیم که تعداد یال‌های متصل به آن بود. در گراف جهت‌دار این مفهوم دو قسمت می‌شود: درجه‌ی ورودی (In-degree) راس $v$ تعداد یال‌هایی است که به $v$ وارد می‌شوند و درجه‌ی خروجی (Out-degree) آن تعداد یال‌هایی است که از $v$ خارج می‌شوند.

![گراف جهت‌دار با چهار راس برای درجه‌ی ورودی و خروجی](../assets/images/level2/digraph_degree.svg){ .figure width="340" }

در گراف بالا راس $1$ درجه‌ی ورودی $0$ و خروجی $2$، راس $2$ و راس $4$ هر کدام درجه‌ی ورودی $1$ و خروجی $1$، و راس $3$ درجه‌ی ورودی $2$ و خروجی $0$ دارند. درجه‌ی ورودی در الگوریتم‌هایی مثل [مرتب‌سازی توپولوژیک](/Level2/topol_sort/) نقش مهمی دارد.

!!! tip "نکته"
    مجموع درجه‌های ورودی و مجموع درجه‌های خروجی هر دو برابر تعداد یال‌هاست، چون هر یال دقیقا یک بار از یک راس خارج و یک بار به یک راس وارد می‌شود.

### نمایش گراف جهت‌دار

مثل گراف بدون جهت، معمولا از لیست مجاورت استفاده می‌کنیم. تنها تفاوت این است که برای یال $u \rightarrow v$ فقط $v$ را به لیست $u$ اضافه می‌کنیم و $u$ را به لیست $v$ اضافه نمی‌کنیم.

در کدهای این درس راس‌ها از $1$ تا $n$ شماره‌گذاری می‌شوند و در مثال‌های با آرایه‌ی ثابت $n\leq10^5$ است.

```cpp linenums="1"

const int MAXN = 100000 + 5;

vector<int> adj[MAXN];

int main() {
    int n, m;
    cin >> n >> m;
    while (m--) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v); // (1)!
    }
}
```

1. برخلاف گراف بدون جهت، خط `#!cpp adj[v].push_back(u)` را نداریم.

حافظه‌ی این ساختار مانند قبل $O(n + m)$ است که $n$ تعداد راس‌ها و $m$ تعداد یال‌هاست.

### DFS در گراف جهت‌دار

خبر خوب این است که برای پیمایش گراف جهت‌دار به الگوریتم جدیدی نیاز نداریم؛ همان [DFS](/Level2/dfs/) بدون هیچ تغییری کار می‌کند. چون در لیست مجاورت هر راس فقط یال‌های خروجی آن ذخیره شده‌اند، DFS خودبه‌خود فقط در جهت یال‌ها حرکت می‌کند.

```cpp linenums="1"

const int MAXN = 100000 + 5;

vector<int> adj[MAXN];
bool visited[MAXN];

void dfs(int v) {
    visited[v] = true;
    for (int u : adj[v])
        if (!visited[u])
            dfs(u);
}
```

هر راس حداکثر یک بار دیده و هر یال حداکثر یک بار بررسی می‌شود، پس پیچیدگی زمانی $O(n + m)$ است.

### قابل دسترس بودن

مهم‌ترین تفاوت گراف جهت‌دار با بدون جهت، در مفهوم قابل دسترس بودن (Reachability) است. در گراف بدون جهت اگر دو راس در یک مولفه‌ی همبند باشند، از هر کدام می‌توان به دیگری رسید. اما در گراف جهت‌دار، وجود مسیر از $u$ به $v$ به این معنا نیست که از $v$ هم بتوان به $u$ رسید؛ این رابطه دیگر متقارن نیست.

![قابل دسترس بودن در گراف جهت‌دار](../assets/images/level2/digraph_reachability.svg){ .figure width="340" }

اگر DFS را از راس $1$ شروع کنیم، هر چهار راس دیده می‌شوند. اما اگر از راس $3$ یا $4$ شروع کنیم، فقط خود همان راس دیده می‌شود، چون هیچ یال خروجی ندارد. پس نتیجه‌ی DFS در گراف جهت‌دار به راس شروع هم بستگی دارد. به مجموعه‌ی راس‌هایی که با دنبال کردن جهت یال‌ها از راس $v$ می‌توان به آن‌ها رسید، راس‌های قابل دسترس از $v$ می‌گوییم؛ در شکل بالا راس‌های $2$، $3$ و $4$ از $1$ قابل دسترس‌اند ولی $1$ از هیچ‌کدام از آن‌ها قابل دسترس نیست.

!!! warning ""
    در گراف جهت‌دار اگر از $u$ بتوان به $v$ رسید، لزوما از $v$ نمی‌توان به $u$ رسید. بسیاری از الگوریتم‌های گراف جهت‌دار مانند مرتب‌سازی توپولوژیک و مولفه‌های قویا همبند (SCC) بر پایه‌ی همین ویژگی ساخته شده‌اند.

### گراف معکوس

گاهی به جای «از $v$ به کجاها می‌توان رسید؟» سوال برعکس را می‌پرسند: «از کدام راس‌ها می‌توان به $v$ رسید؟» DFS معمولی از $v$ فقط یال‌های خروجی را دنبال می‌کند و به این سوال جواب نمی‌دهد. راه حل ساده‌ای وجود دارد: جهت همه‌ی یال‌ها را برعکس کنیم. به گرافی که از برعکس کردن جهت تمام یال‌ها به دست می‌آید، گراف معکوس (Reverse Graph) می‌گویند.

در گراف معکوس، مسیر $u \rightarrow \dots \rightarrow v$ به مسیر $v \rightarrow \dots \rightarrow u$ تبدیل می‌شود. پس «راس‌هایی که در گراف اصلی به $v$ می‌رسند» دقیقا همان «راس‌های قابل دسترس از $v$ در گراف معکوس» هستند و با یک DFS معمولی از $v$ روی گراف معکوس پیدا می‌شوند.

```cpp linenums="1"
const int MAXN = 100000 + 5;
vector<int> adj[MAXN], radj[MAXN];

int main() {
    int n, m;
    cin >> n >> m;
    while (m--) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        radj[v].push_back(u); // (1)!
    }
}
```

1. هم‌زمان با ساختن گراف اصلی، گراف معکوس را هم می‌سازیم؛ یال $u \rightarrow v$ در گراف معکوس به $v \rightarrow u$ تبدیل می‌شود.

!!! tip "نکته"
    این ترفند در سوالاتی که یک راس مقصد ثابت دارند خیلی به کار می‌آید؛ مثلا «کدام راس‌ها می‌توانند به خروجی برسند؟» را با یک DFS از خروجی روی گراف معکوس در $O(n + m)$ جواب می‌دهیم، به جای این‌که از هر راس جداگانه DFS بزنیم.

### گراف تابعی

حالت خاص و پرکاربردی از گراف جهت‌دار، گرافی است که درجه‌ی خروجی **هر** راس دقیقا $1$ باشد. چنین گرافی را می‌توان با یک آرایه‌ی $nxt$ نشان داد که $nxt_v$ تنها راسی است که از $v$ به آن یال داریم؛ به همین دلیل به آن گراف تابعی (Functional Graph) می‌گویند. برای مثال آرایه‌ی $nxt = [2, 3, 1, 1, 4]$ گراف زیر را می‌سازد:

![گراف تابعی با یک دور](../assets/images/level2/digraph_functional.svg){ .figure width="400" }

اگر از راسی شروع کنیم و مدام $nxt$ را دنبال کنیم، چون تعداد راس‌ها متناهی است، دیر یا زود به راسی می‌رسیم که قبلا دیده‌ایم و از آن‌جا به بعد در یک دور می‌چرخیم. پس هر مولفه‌ی گراف تابعی دقیقا یک دور دارد و بقیه‌ی راس‌ها با مسیرهایی به این دور وصل می‌شوند (در شکل بالا دور $1 \rightarrow 2 \rightarrow 3 \rightarrow 1$ و مسیر $5 \rightarrow 4 \rightarrow 1$).

??? success "چرا هر مولفه دقیقا یک دور دارد؟"
    منظور از مولفه در این‌جا مولفه‌ی همبند **بعد از نادیده گرفتن جهت یال‌ها** است. از هر راس که شروع کنیم سرانجام به یک دور می‌رسیم. برای هر یال $u\to v$، مسیر $u$ بعد از یک قدم دقیقا همان مسیر $v$ است. پس دو سر هر یال به یک دور می‌رسند. در یک مسیر بدون توجه به جهت یال‌ها هم این برابری را قدم به قدم به کار می‌بریم؛ بنابراین همه‌ی راس‌های یک مولفه به همان دور می‌رسند.

سوال رایج در این گراف‌ها این است که با شروع از $v$ بعد از چند قدم به دور می‌رسیم و طول دور چقدر است. چون از هر راس فقط یک راه وجود دارد، کافی است مسیر را دنبال کنیم و زمان دیدن هر راس را ثبت کنیم؛ اولین راسی که دوباره دیده می‌شود شروع دور است.

```cpp linenums="1"

int n;
cin >> n;
vector<int> nxt(n + 1), seen(n + 1, 0); // (1)!
for (int i = 1; i <= n; i++) cin >> nxt[i];

int v;
cin >> v;
int step = 0;
while (seen[v] == 0) {
    step++;
    seen[v] = step; // (2)!
    v = nxt[v];
}
int tail = seen[v] - 1; // (3)!
int cycle_len = step - tail;
```

1. در `#!cpp seen[v]` شماره‌ی قدمی که در آن به $v$ رسیدیم را نگه می‌داریم؛ صفر یعنی هنوز دیده نشده.

2. راس‌ها را به ترتیب رسیدن با $1, 2, 3, \dots$ شماره می‌زنیم.

3. راسی که دوباره دیده می‌شود همان شروع دور است. راس‌های قبل از آن (به تعداد `#!cpp seen[v] - 1`) روی مسیر ورودی و بقیه‌ی `#!cpp step - tail` راس روی دور هستند.

مثلا در شکل بالا با شروع از $5$ به ترتیب $5,4,1,2,3$ را می‌بینیم و دوباره به $1$ می‌رسیم. پس بعد از $2$ قدم وارد دوری به طول $3$ شده‌ایم. اگر از خود $2$ شروع کنیم، فاصله تا دور صفر است.

!!! warning "دیدن یک راس به معنی روی دور بودن آن نیست"
    عددهای `#!cpp seen` فقط برای **همین شروع** معنی دارند. مثلا اگر بعد از پیمایش قبلی از $4$ شروع کنیم، قبلا آن را دیده‌ایم ولی $4$ روی دور نیست. برای اجرای مستقل باید این شماره‌ها را از نو بسازیم؛ تکرار این کار برای تمام شروع‌ها ممکن است $O(n^2)$ زمان ببرد.

#### مسئله: فاصله تا دور و طول آن برای همه‌ی راس‌ها

می‌خواهیم برای هر راس دو **عدد** پیدا کنیم: فاصله تا اولین راس روی دور و طول آن دور. نمی‌خواهیم برای هر راس فهرست کامل اعضای دور را جداگانه چاپ کنیم؛ حتی در یک دور $n$تایی، اندازه‌ی چنین خروجی‌ای $n^2$ است.

??? success "راه حل خطی"
    مثل [DFS](/Level2/dfs/) سه وضعیت می‌گذاریم: ندیده ($0$)، روی مسیر فعلی ($1$) و تمام‌شده ($2$). از هر راس ندیده شروع می‌کنیم و تا وقتی به راس جدید می‌رسیم، آن را به مسیر اضافه می‌کنیم. دو حالت داریم:

    + به راسی از همین مسیر رسیده‌ایم. از جای قبلی آن راس تا انتهای مسیر دقیقا یک دور است. فاصله‌ی همه‌ی اعضای این بخش صفر و طول دورشان برابر تعداد اعضای این بخش است.
    + به راسی تمام‌شده رسیده‌ایم. جوابش را داریم و نباید دور تازه‌ای تشخیص بدهیم. مثلا اگر اول از $4$ شروع کرده باشیم و بعد از $5$ به $4$ برسیم، فقط یک قدم به فاصله‌ی $4$ اضافه می‌کنیم.

    حالا مسیر را از آخر به اول می‌خوانیم. برای هر راسی که هنوز جواب ندارد، جواب راس بعدی آماده است. طول دور تغییر نمی‌کند و فاصله یکی زیاد می‌شود.

    ```cpp linenums="1"
    vector<int> state(n + 1), pos(n + 1), dist(n + 1), len(n + 1);
    for (int start = 1; start <= n; start++) {
        if (state[start] != 0) continue;
        vector<int> path;
        int v = start;
        while (state[v] == 0) {
            state[v] = 1;
            pos[v] = path.size();
            path.push_back(v);
            v = nxt[v];
        }
        int end = path.size();
        if (state[v] == 1) { // (1)!
            int first = pos[v];
            for (int i = first; i < end; i++) {
                int u = path[i];
                dist[u] = 0;
                len[u] = end - first;
                state[u] = 2;
            }
            end = first;
        }
        for (int i = end - 1; i >= 0; i--) { // (2)!
            int u = path[i];
            dist[u] = dist[nxt[u]] + 1;
            len[u] = len[nxt[u]];
            state[u] = 2;
        }
    }
    ```

    1. فقط در این حالت `#!cpp pos[v]` به مسیر فعلی مربوط است. حتی اگر یال یک راس به خودش برگردد، طول دور به درستی یک می‌شود.
    2. اگر دور تازه‌ای پیدا کرده‌ایم، اعضای آن را از بخش باقی‌مانده کنار گذاشته‌ایم؛ وگرنه همه‌ی مسیر را برمی‌گردیم.

    از همان ورودی `#!cpp nxt` کد قبل استفاده می‌کنیم. هر راس فقط یک بار وارد یک مسیر و یک بار تمام می‌شود؛ پس زمان و حافظه برای محاسبه‌ی تمام جواب‌ها $O(n)$ است.

### منابع بیشتر

+ [Directed graphs - CPH](https://usaco.guide/CPH.pdf#page=155)
+ [Depth First Search](https://cp-algorithms.com/graph/depth-first-search.html)

## سوال ها 
 <form name="cf-handel-form" class="cf-handel-form" onsubmit="return cf_status_checker()">
  <input type="text" id="cf-handel" name="cf-handel" class="handel-input" placeholder="هندل کدفرسز:"><br>
  <input type="submit" value="Submit" class="md-button cf-handel-button">
</form> | سوال | سختی | تگ ها | جاج | 
| :-----: | :----: | :----: | :----: | 
|[Trained?](https://atcoder.jp/contests/abc065/tasks/abc065_b){:target="_blank"}|800|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Tour](https://atcoder.jp/contests/abc204/tasks/abc204_c){:target="_blank"}|1100|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-atcoder: [Atcoder](https://atcoder.jp){:target="_blank"}|
|[Planets Cycles](https://cses.fi/problemset/task/1751){:target="_blank"}|1500|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Graph Without Long Directed Paths](https://codeforces.com/contest/1144/problem/F){:target="_blank"}|1800|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Cycle](https://codeforces.com/contest/117/problem/c){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Flight Routes Check](https://cses.fi/problemset/task/1682){:target="_blank"}|2000|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-cses: [CSES](https://cses.fi){:target="_blank"}|
|[Mr. Kitayuta's Technology](https://codeforces.com/contest/505/problem/D){:target="_blank"}|2200|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
|[Phoenix and Odometers](https://codeforces.com/problemset/problem/1515/G){:target="_blank"}|2800|<details> <summary>Spoiler</summary> <ul><li>[گراف جهتدار (Digraph)](/Level2/digraph){:target="_blank"}</li></ul> </details>|:judge-codeforces: [Codeforces](https://codeforces.com/){:target="_blank"}|
