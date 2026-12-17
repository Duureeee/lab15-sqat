# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Б.Дүүрэнбилэг
- **Оюутны код:** B232270032
- **GitHub:** Duureeee
- **Хувилбар:** ганцаарчилсан (хамтрагчгүй) — Хэсэг 3-ын нөөц хувилбар: өөрийн review + AI review (`review-ai.md`)

`results/versions.txt`:

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /opt/apache-maven-3.9.9
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "5.15.167.4-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI (`mvn -B verify`):
1. **Checkstyle** (`validate` үе шат) — кодын хэв маяг, зөрчил байвал шууд улаан
2. **Surefire** (`test` үе шат) — нэгжийн тестүүд
3. **JaCoCo** (`verify` үе шат) — шугамын хамралт ≥ 80%

Эхлэлийн байдал (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations`, `Tests run: 4`, `All coverage checks have been met`, `BUILD SUCCESS`.

Тэмдэглэл: Ubuntu-гийн `apt`-ын Maven 3.8 нь хуучин maven-compiler-plugin 3.1 ашигладаг тул `release 17`-г ойлгохгүй
«Source option 5 is no longer supported» алдаа өгсөн. Apache Maven 3.9.9 суулгаж шийдсэн (CI дээр Maven 3.9 ажилладаг).

## Хэсэг 1: Репо ба хамгаалагдсан main

Settings → Rules → Rulesets → `protect-main`:

| Тохиргоо | Утга |
|---|---|
| Target | `main` (Default branch) |
| Enforcement status | Active |
| Bypass list | хоосон |
| Restrict deletions | идэвхтэй |
| Require a pull request before merging | идэвхтэй, Required approvals = **0** (ганцаараа — GitHub автороо өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | идэвхтэй, check: **build** (GitHub Actions) |
| Require branches to be up to date before merging | идэвхтэй |
| Block force pushes | идэвхтэй |

main руу шууд push хийх оролдлого татгалзагдсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 — multiply, divide

- PR #1: https://github.com/Duureeee/lab15-sqat/pull/1 (Squash and merge)
- Локал баталгаажуулалт: `results/mvn-verify-pr1.txt` (10 тест), review-ийн засварын дараа `results/mvn-verify-pr1-review.txt` (13 тест) — хоёулаа BUILD SUCCESS, CI ногоон.
- Review: өөрийн 3 inline сэтгэгдэл (1+ цагийн завсарлагааны дараа) + AI review (`review-ai.md`, 5 олдвор).

### Review-ийн олдворууд

| # | Олдвор (мөр) | Checklist-ийн чиглэл | Хэн олсон | Авторын хариу |
|---|---|---|---|---|
| 1 | `return a * b;` — `multiply(Integer.MAX_VALUE, 2)` чимээгүй overflow | 1. Зөв байдал | Өөрөө (inline) + AI-1 | **Зассан** — `Math.multiplyExact`, тест `multiplyOverflowThrows` |
| 2 | `divideTruncates` — зөвхөн `divide(7, 2)`; сөрөг тооны таслалт (`divide(-7, 2)`) тестлэгдээгүй | 2. Тестүүд | Өөрөө (inline) | **Зассан** — тест `divideNegativeTruncatesTowardZero` (`-3`) |
| 3 | `divide`-ийн Javadoc — таслалтын чиглэлийг (0 руу) заагаагүй | 3. Уншигдах байдал | Өөрөө (inline) | **Зассан** — Javadoc-д жишээтэй бичсэн |
| 4 | `return a / b;` — `Integer.MIN_VALUE / -1` overflow | 1. Зөв байдал | AI-2 | **Зассан** — `ArithmeticException`, тест `divideMinValueByMinusOneThrows` |
| 5 | `IllegalArgumentException` → `ArithmeticException` болгох | 5. Дизайн | AI-3 | **Няцаасан** — TODO/шаардлага `IllegalArgumentException`-ийг тодорхой шаардсан |
| 6 | Тестэд алдааны мессежийн текстийг шалгах нь эмзэг | 2. Тестүүд | AI-4 | **Няцаасан** — мессеж нь гэрээний хэсэг |
| 7 | Методуудыг `static` болгох | 5. Дизайн | AI-5 | **Няцаасан** — PR-ын хүрээнээс гадуур, API эвдэнэ (жижиг PR) |

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

- PR #2: https://github.com/Duureeee/lab15-sqat/pull/2 (3 commit: ❌ Checkstyle → ❌ JaCoCo → ✅, Squash and merge)

**Commit 1 — Checkstyle улаан** (`results/pr2-1-checkstyle.txt`):

```
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

**Commit 2 — JaCoCo улаан** (`results/pr2-2-coverage.txt`): хэв маягийг зассаны дараа Checkstyle 0 зөрчил, 13 тест ногоон, гэхдээ:

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Хамралт лабын жишээн дээрх 0.70 биш 0.75 гарсан: PR #1-ийн review-ийн засвараар `divide`-д 2 мөр (MIN_VALUE шалгалт)
нэмэгдэж хамрагдсан мөр 9 болсон тул тестгүй `percentOf`-ийн 3 мөртэй нийлээд 9/12 = 0.75 < 0.80.

**Commit 3 — ногоон** (`results/pr2-3-green.txt`): `percentOf`-д 3 тест (энгийн, бутархай, `b == 0` салаа):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle үе шатууд дарааллаар ажилладаг:
`validate → compile → test → package → verify`. Checkstyle `validate` үе шатанд холбогдсон тул хамгийн эхэнд ажиллаж,
зөрчил олмогц build зогсоно — `test` (Surefire) болон `verify` (JaCoCo check) үе шатанд хүрэхгүй. Тиймээс хаалгууд
нэг нэгээрээ илэрнэ: эхлээд хэв маяг, дараа нь тест, сүүлд хамралт.

## Дүгнэлт

Review-ээр CI барьж чадахгүй зүйлсийг олсон: `multiply`-ийн overflow, сөрөг тооны таслалтын тест дутуу байсан, Javadoc
дутуу — эдгээр нь Checkstyle-ын хэв маяг, 80%-ийн хамралтыг бүрэн хангаж байсан ч зөв байдал, ойлгомжийн асуудал байв.
Харин CI хүний анзаардаггүй механик зүйлсийг алдаагүй барьсан: 6 Checkstyle зөрчил (нэр, `{}`, зай) болон тестгүй
3 мөр — хүн review дээр зайгүй `*`-ийг амархан алгасна. 100% хамралт ч гэсэн зөв тестийг баталгаажуулдаггүй гэдгийг
`divide(-7, 2)` жишээ харуулсан: мөр хамрагдсан ч сөрөг утгын зан төлөв шалгагдаагүй байв. AI review хэрэгтэй
олдвор (MIN_VALUE / -1) өгсөн ч 5-аас 3 нь худал дохио байсан тул AI-ийн олдвор бүрийг спецификацитай тулгаж шийдвэрлэх
шаардлагатай. «Жижиг PR, түргэн эргэлт» зарчим батлагдсан: PR бүр жижиг тул diff-ийг бүтнээр нь уншиж, улаан CI-ийн
шалтгааныг нэг логоос шууд олж, хэдэн минутад засаж чадсан. Main хамгаалагдсан тул «түр шууд push хийе» гэх уруу таталт
ч боломжгүй болсон. Энэ процессыг (feature branch + PR + CI хаалга) курсын төслүүддээ хэрэглэнэ, ялангуяа багаар
ажиллахад review-ийн ачааллыг CI-ийн механик шалгалт ихээхэн хөнгөлдөг.

## AI ашиглалт

- PR #1-ийн review-д AI (Claude)-ийг нэмэлт шүүлтүүр болгон ашигласан: prompt, олдвор бүр, хүлээн авсан/няцаасан шийдвэр `review-ai.md`-д.
- Олдворын харьцуулалт: өөрөө 3 олдвор, AI 5 олдвор; давхцсан 1 (multiply overflow); AI-ийн олдворын 60% (3/5) худал дохио — Лекц 15-ын ~25%-аас өндөр.
