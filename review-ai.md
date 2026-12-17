# PR #1-ийн AI review (Хэсэг 3, ганцаарчилсан хувилбар)

- **AI:** Claude (Anthropic), Claude Code вэб сесс
- **Огноо:** 2026-12-17
- **Оролт:** PR #1-ийн diff (`git diff main...feature/multiply-divide`) + `review-checklist.md`

## Prompt

```
Чи туршлагатай Java code reviewer. Доорх PR-ын diff-ийг review-checklist.md-ийн
6 чиглэлээр (Correctness, Tests, Readability, Security, Design, Process) шалга.
Олдвор бүрт: файл + мөр, чиглэл, асуудал, санал болгох засвар.
Эргэлзсэн зүйлээ асуулт хэлбэрээр бич. "LGTM" маягийн ерөнхий сэтгэгдэл бүү бич.

<review-checklist.md>
<git diff main...feature/multiply-divide>
```

## AI-ийн олдворууд ба миний шийдвэр

| # | Байршил | Чиглэл | AI-ийн олдвор | Миний шийдвэр |
|---|---|---|---|---|
| AI-1 | `Calculator.java` — `return a * b;` | Correctness | `multiply(Integer.MAX_VALUE, 2)` чимээгүй overflow болж `-2` буцаана. `Math.multiplyExact` ашиглаж, overflow-ийн тест нэмэхийг санал болгов. | **Хүлээн авсан** — зассан (`Math.multiplyExact` + `multiplyOverflowThrows` тест). Миний inline сэтгэгдэл #1-тэй ижил олдвор. |
| AI-2 | `Calculator.java` — `return a / b;` | Correctness | `divide(Integer.MIN_VALUE, -1)` нь int-ийн мужаас хэтэрч `Integer.MIN_VALUE` буцаана (exception гарахгүй). | **Хүлээн авсан** — зассан (`ArithmeticException` + `divideMinValueByMinusOneThrows` тест). Би өөрөө олоогүй байсан. |
| AI-3 | `Calculator.java` — `throw new IllegalArgumentException(...)` | Design | Java-д 0-д хуваахад стандарт нь `ArithmeticException` тул түүнийг ашиглах нь зүйтэй. | **Няцаасан (худал дохио)** — starter-ийн TODO болон лабын шаардлага `IllegalArgumentException`-ийг тодорхой шаардсан. Гэрээг (спецификацийг) review-ээр өөрчлөхгүй. |
| AI-4 | `CalculatorTest.java` — `assertEquals("0-д хуваах боломжгүй", ex.getMessage())` | Tests | Мессежийн текстийг тестээр шалгах нь эмзэг (brittle) — текст өөрчлөгдвөл тест унана. | **Няцаасан** — мессеж нь TODO-д заасан гэрээний хэсэг; өөрчлөгдвөл тест унах нь зөв. |
| AI-5 | `Calculator.java` — класс бүхэлдээ | Design | Төлөвгүй класс тул методуудыг `static` болгох нь зүйтэй. | **Няцаасан (худал дохио)** — энэ PR-ын хүрээнээс гадуур, одоо байгаа `add/subtract`-ийн API болон тестүүдийг эвдэнэ. Жижиг PR зарчим. |

## Дүн

- AI 5 олдвор гаргасан: 2 хүлээн авсан (40%), 3 няцаасан (60% худал дохио).
- Лекц 15-д дурдсан ~25%-аас өндөр гарсан: AI спецификаци (TODO-ийн шаардлага) болон PR-ын хүрээг мэдэхгүй
  тул «ерөнхий сайн дадал»-ыг асуудал гэж үзсэн.
- Миний өөрийн олдворуудаас (inline #2 `divide(-7, 2)` тест дутуу, #3 Javadoc-д таслалтын дүрэм дутуу) AI
  нэгийг нь ч олоогүй; харин AI-2 (`MIN_VALUE / -1`)-ыг зөвхөн AI олсон.
