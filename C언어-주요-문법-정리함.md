<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 정리해 줄게!</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3><strong>1.1 프로그램 구조</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 표준 입출력 라이브러리

int main() {
    printf("Hello, World!\n");  // 출력 함수
    return 0;  // 프로그램 종료
}
</code></pre>
<hr>
<h2><strong>2. 변수와 자료형</strong></h2>
<h3><strong>2.1 기본 자료형</strong></h3>

자료형 | 크기(바이트) | 설명
-- | -- | --
char | 1 | 문자 (ASCII 코드)
int | 4 | 정수형
float | 4 | 실수형 (단정도)
double | 8 | 실수형 (배정도)


<pre><code class="language-c">int a = 5, b = 10;
int sum = a + b;  // 15
</code></pre>
<hr>
<h2><strong>4. 조건문과 반복문</strong></h2>
<h3><strong>4.1 if-else 조건문</strong></h3>
<pre><code class="language-c">if (조건) {
    // 실행 코드
} else if (다른 조건) {
    // 실행 코드
} else {
    // 실행 코드
}
</code></pre>
<pre><code class="language-c">int num = 10;
if (num &gt; 0) {
    printf("양수입니다.");
} else if (num &lt; 0) {
    printf("음수입니다.");
} else {
    printf("0입니다.");
}
</code></pre>
<h3><strong>4.2 switch 문</strong></h3>
<pre><code class="language-c">switch (변수) {
    case 값1:
        // 실행 코드
        break;
    case 값2:
        // 실행 코드
        break;
    default:
        // 실행 코드
}
</code></pre>
<pre><code class="language-c">char grade = 'B';
switch (grade) {
    case 'A':
        printf("훌륭합니다!\n");
        break;
    case 'B':
        printf("좋습니다!\n");
        break;
    default:
        printf("다음에 더 노력하세요.\n");
}
</code></pre>
<h3><strong>4.3 반복문</strong></h3>
<h4><strong>for 반복문</strong></h4>
<pre><code class="language-c">for (초기화; 조건; 증감) {
    // 실행 코드
}
</code></pre>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    printf("%d\n", i);
}
</code></pre>
<h4><strong>while 반복문</strong></h4>
<pre><code class="language-c">while (조건) {
    // 실행 코드
}
</code></pre>
<pre><code class="language-c">int i = 0;
while (i &lt; 5) {
    printf("%d\n", i);
    i++;
}
</code></pre>
<h4><strong>do-while 반복문</strong></h4>
<pre><code class="language-c">do {
    // 실행 코드
} while (조건);
</code></pre>
<pre><code class="language-c">int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i &lt; 5);
</code></pre>
<hr>
<h2><strong>5. 배열과 문자열</strong></h2>
<h3><strong>5.1 배열</strong></h3>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d", arr[2]);  // 3 출력
</code></pre>
<h3><strong>5.2 문자열</strong></h3>
<pre><code class="language-c">char str[] = "Hello";
printf("%s", str);
</code></pre>
<hr>
<h2><strong>6. 함수</strong></h2>
<pre><code class="language-c">반환형 함수이름(매개변수) {
    // 실행 코드
    return 값;
}
</code></pre>
<pre><code class="language-c">int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("%d", result);  // 7 출력
}
</code></pre>
<hr>
<h2><strong>7. 포인터</strong></h2>
<pre><code class="language-c">int a = 10;
int *ptr = &amp;a;  // 포인터 선언 및 주소 저장
printf("%d", *ptr);  // 10 출력
</code></pre>
<hr>
<h2><strong>8. 구조체</strong></h2>
<pre><code class="language-c">struct Student {
    char name[20];
    int age;
};

struct Student s1 = {"Alice", 20};
printf("%s, %d", s1.name, s1.age);
</code></pre>
<hr>
<p>이 정도면 C 언어의 핵심 문법을 정리한 거야! 더 궁금한 게 있으면 질문해 줘 😊</p></body></html><!--EndFragment-->
</body>
</html>