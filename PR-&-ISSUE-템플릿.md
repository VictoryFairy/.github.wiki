<h1>이슈</h1>
<p>이슈는 적당한 크기로</p>
<ul>
<li>
<p>마일스톤 활용 예시</p>
<p><a href="https://applecider2020.tistory.com/27">https://applecider2020.tistory.com/27</a></p>
</li>
</ul>

브랜치 접두사 | 의미
-- | --
Feature | 기능추가(테스트코드 포함), CSS 등 사용자 UI 디자인 변경
Fix | 버그 수정
Refactor | 기능 변경 없이 코드수정된 경우
Test | 테스트 코드만 추가하거나 수정할 때
Config | 환경설정 및 라이브러리 설정(패키지 매니저 수정)
Chore | 파일 혹은 폴더명 수정하거나 옮기는 경우 그 외 기타 수정(코드 포맷팅), 오타 정정
Docs | 문서 작성 및 수정(README 수정)


<h1>이슈 템플릿</h1>
<h2>Feature</h2>
<pre><code class="language-markdown">---
name: Feature
about: 기능 개발
title: '[Feature] TITLE'
labels: ✨Feature✨
assignees: ''
---

## 🤷‍♂️ Description
&lt;!-- 어떤 것을 구현할지 설명해주세요. --&gt;

## 📝 Check Point
&lt;!-- 세부 구현 사항을 리스트로 작성해주세요. --&gt;

- [X] 세부 구현 사항 1
- [ ] 세부 구현 사항 2
- [ ] 세부 구현 사항 3

## 📷 Screenshots(선택)

&lt;!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!--&gt;

&lt;!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!--&gt;
</code></pre>
<h2>Fix</h2>
<pre><code class="language-markdown">---
name: Fix
about: 버그 수정
title: '[Fix] TITLE'
labels: 🐛Fix🐛
assignees: ''
---

## 🤷‍♂️ Description
&lt;!-- 어떤 버그를 수정할지 설명해주세요. --&gt;

## 📝 Check Point
&lt;!-- 세부 수정 사항을 리스트로 작성해주세요. --&gt;

- [X] 세부 수정 사항 1
- [ ] 세부 수정 사항 2
- [ ] 세부 수정 사항 3

## ⚙ Environments
&lt;!--버그가 생긴 개발환경을 알려주세요!--&gt;

- OS: [e.g. Windows]
- Browser [e.g. Chrome, Safari]
- Version [e.g. 100]
## 📷 Screenshots(선택)

&lt;!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!--&gt;

&lt;!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!--&gt;
</code></pre>
<h2>Refactor</h2>
<pre><code class="language-markdown">---
name: Refactor
about: 리팩토링
title: '[Refactor] TITLE'
labels: ♻️Refactor♻️
assignees: ''

---
## 🤷‍♂️ Description
&lt;!-- 리팩토링하고자 하는 것에 대해 작성해 주세요. --&gt;

## 📝 Check Point
&lt;!-- 리팩토링 사항을 리스트로 작성해주세요. --&gt;

- [X] 리팩토링 사항 1
- [ ] 리팩토링 사항 2
</code></pre>
<h2>Chore</h2>
<pre><code class="language-markdown">---
name: Chore
about: 기타 수정 사항
title: '[Chore] TITLE'
labels: 🚚Chore✏️
assignees: ''

---
## 🤷‍♂️ Description
&lt;!-- 수정사항에 대해 작성해 주세요. --&gt;

## 📝 Check Point
&lt;!-- 세부 수정 사항을 리스트로 작성해주세요. --&gt;

- [X] 세부 수정 사항 1
- [ ] 세부 수정 사항 2
- [ ] 세부 수정 사항 3

</code></pre>
<h2>Test</h2>
<pre><code class="language-markdown">---
name: Test
about: 테스트 코드 작성 및 변경
title: &quot;[Test] TITLE&quot;
labels: ✅Test✅
assignees: ''
---

## 🤷‍♂️ Description
&lt;!-- 테스트 하고자 하는 기능에 대해 작성해 주세요. --&gt;

1. 기능 1
2. 기능 2

## 📝 Check Point
&lt;!-- 기능별 세부 엣지케이스를 체크 리스트로 작성해주세요. --&gt;

-  기능 1
  - [X] 엣지 케이스 1
  - [ ] 엣지 케이스 2
  - [ ] 엣지 케이스 3
</code></pre>
<h2>Docs</h2>
<pre><code class="language-markdown">---
name: Docs
about: 문서 작성 및 수정
title: '[Docs] TITLE'
labels: 📝Docs📝
assignees: ''
---
## 🤷‍♂️ Description
&lt;!-- 작성하고자하는 내용에 대해 작성해 주세요. --&gt;

## 📝 Check Point
&lt;!-- 작성 내용 리스트로 작성해주세요. --&gt;

- [X] 작성 내용 1
- [ ] 작성 내용 2
</code></pre>
<h2>Config</h2>
<pre><code class="language-markdown">---
name: Config
about: 환경 설정, 라이브러리 추가 및 설정
title: '[Config] TITLE'
labels: 🔧Config📦
assignees: ''

---
## 🤷‍♂️ Description
&lt;!-- 변경된 환경설정에 대해 작성해 주세요. --&gt;
&lt;!-- ### 환경설정 추가/변경 --&gt;
&lt;!-- ### 라이브러리 추가/변경 --&gt;

##  ❓Why❓
&lt;!-- 추가한 이유에 대해 작성해 주세요. --&gt;
&lt;!-- ### 환경설정 추가/변경 --&gt;
&lt;!-- ### 라이브러리 추가/변경 --&gt;

## 📝 Check Point
&lt;!-- 작성 내용 리스트로 작성해주세요. --&gt;

- [X] 작성 내용 1
- [ ] 작성 내용 2

</code></pre>
<h1>PR 템플릿</h1>
<pre><code class="language-markdown">## 🤷‍♂️ Description

&lt;!-- 구현 한 기능에 대해 작성해 주세요. --&gt;

## 📝 Primary Commits

&lt;!-- 세부 구현 사항을 리스트로 작성해주세요. --&gt;

- [X] 세부 구현 사항 1
- [ ] 세부 구현 사항 2
- [ ] 세부 구현 사항 3

## 📷 Screenshots

&lt;!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!--&gt;

&lt;!--BE의 경우 API 테스트 결과를 첨부해주세요--&gt;

&lt;!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!--&gt;

&lt;!-- 이슈번호를 작성해주세요. --&gt;
&lt;!-- 여러 이슈를 입력시 comma(,) 단위로 구분해주세요 --&gt;
&lt;!-- ex) close #10, resolves #123 --&gt;

&lt;!-- ex) --&gt;
&lt;!-- closes #1 --&gt; 

</code></pre>
<h3>PR 제목</h3>
<p>{브랜치명}: 제목</p>
<p>ex) Feature/BE/#12: 제목</p>
<h3>이슈 제목</h3>
<p>ex) [Feature] 제목</p>
<p><a href="https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue">Linking a pull request to an issue - GitHub Docs</a></p>
<p><a href="https://2jinishappy.tistory.com/337">좋은 Pull Request를 만드는 방법과 PR Template 구성</a></p>
<!-- notionvc: c821af19-56bf-410b-a07a-2c941e3d0c0a --># 이슈

이슈는 적당한 크기로

- 마일스톤 활용 예시
    
    https://applecider2020.tistory.com/27
    

| 브랜치 접두사 | 의미 |
| --- | --- |
| Feature | 기능추가(테스트코드 포함), CSS 등 사용자 UI 디자인 변경 |
| Fix | 버그 수정 |
| Refactor | 기능 변경 없이 코드수정된 경우 |
| Test | 테스트 코드만 추가하거나 수정할 때 |
| Config | 환경설정 및 라이브러리 설정(패키지 매니저 수정) |
| Chore | 파일 혹은 폴더명 수정하거나 옮기는 경우 그 외 기타 수정(코드 포맷팅), 오타 정정 |
| Docs | 문서 작성 및 수정(README 수정) |

# 이슈 템플릿

## Feature

```markdown
---
name: Feature
about: 기능 개발
title: '[Feature] TITLE'
labels: ✨Feature✨
assignees: ''
---

## 🤷‍♂️ Description
<!-- 어떤 것을 구현할지 설명해주세요. -->

## 📝 Check Point
<!-- 세부 구현 사항을 리스트로 작성해주세요. -->

- [X] 세부 구현 사항 1
- [ ] 세부 구현 사항 2
- [ ] 세부 구현 사항 3

## 📷 Screenshots(선택)

<!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!-->

<!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!-->
```

## Fix

```markdown
---
name: Fix
about: 버그 수정
title: '[Fix] TITLE'
labels: 🐛Fix🐛
assignees: ''
---

## 🤷‍♂️ Description
<!-- 어떤 버그를 수정할지 설명해주세요. -->

## 📝 Check Point
<!-- 세부 수정 사항을 리스트로 작성해주세요. -->

- [X] 세부 수정 사항 1
- [ ] 세부 수정 사항 2
- [ ] 세부 수정 사항 3

## ⚙ Environments
<!--버그가 생긴 개발환경을 알려주세요!-->

- OS: [e.g. Windows]
- Browser [e.g. Chrome, Safari]
- Version [e.g. 100]
## 📷 Screenshots(선택)

<!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!-->

<!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!-->
```

## Refactor

```markdown
---
name: Refactor
about: 리팩토링
title: '[Refactor] TITLE'
labels: ♻️Refactor♻️
assignees: ''

---
## 🤷‍♂️ Description
<!-- 리팩토링하고자 하는 것에 대해 작성해 주세요. -->

## 📝 Check Point
<!-- 리팩토링 사항을 리스트로 작성해주세요. -->

- [X] 리팩토링 사항 1
- [ ] 리팩토링 사항 2
```

## Chore

```markdown
---
name: Chore
about: 기타 수정 사항
title: '[Chore] TITLE'
labels: 🚚Chore✏️
assignees: ''

---
## 🤷‍♂️ Description
<!-- 수정사항에 대해 작성해 주세요. -->

## 📝 Check Point
<!-- 세부 수정 사항을 리스트로 작성해주세요. -->

- [X] 세부 수정 사항 1
- [ ] 세부 수정 사항 2
- [ ] 세부 수정 사항 3

```

## Test

```markdown
---
name: Test
about: 테스트 코드 작성 및 변경
title: "[Test] TITLE"
labels: ✅Test✅
assignees: ''
---

## 🤷‍♂️ Description
<!-- 테스트 하고자 하는 기능에 대해 작성해 주세요. -->

1. 기능 1
2. 기능 2

## 📝 Check Point
<!-- 기능별 세부 엣지케이스를 체크 리스트로 작성해주세요. -->

-  기능 1
  - [X] 엣지 케이스 1
  - [ ] 엣지 케이스 2
  - [ ] 엣지 케이스 3
```

## Docs

```markdown
---
name: Docs
about: 문서 작성 및 수정
title: '[Docs] TITLE'
labels: 📝Docs📝
assignees: ''
---
## 🤷‍♂️ Description
<!-- 작성하고자하는 내용에 대해 작성해 주세요. -->

## 📝 Check Point
<!-- 작성 내용 리스트로 작성해주세요. -->

- [X] 작성 내용 1
- [ ] 작성 내용 2
```

## Config

```markdown
---
name: Config
about: 환경 설정, 라이브러리 추가 및 설정
title: '[Config] TITLE'
labels: 🔧Config📦
assignees: ''

---
## 🤷‍♂️ Description
<!-- 변경된 환경설정에 대해 작성해 주세요. -->
<!-- ### 환경설정 추가/변경 -->
<!-- ### 라이브러리 추가/변경 -->

##  ❓Why❓
<!-- 추가한 이유에 대해 작성해 주세요. -->
<!-- ### 환경설정 추가/변경 -->
<!-- ### 라이브러리 추가/변경 -->

## 📝 Check Point
<!-- 작성 내용 리스트로 작성해주세요. -->

- [X] 작성 내용 1
- [ ] 작성 내용 2

```

# PR 템플릿

```markdown
## 🤷‍♂️ Description

<!-- 구현 한 기능에 대해 작성해 주세요. -->

## 📝 Primary Commits

<!-- 세부 구현 사항을 리스트로 작성해주세요. -->

- [X] 세부 구현 사항 1
- [ ] 세부 구현 사항 2
- [ ] 세부 구현 사항 3

## 📷 Screenshots

<!--스크린샷으로 보여줄 수 있는 이미지가 있다면 첨부해주세요!-->

<!--BE의 경우 API 테스트 결과를 첨부해주세요-->

<!--마지막으로 이슈 생성 시 우측의 옵션들을 체크했는지 확인해주세요!-->

<!-- 이슈번호를 작성해주세요. -->
<!-- 여러 이슈를 입력시 comma(,) 단위로 구분해주세요 -->
<!-- ex) close #10, resolves #123 -->

<!-- ex) -->
<!-- closes #1 --> 

```

### PR 제목

{브랜치명}: 제목

ex) Feature/BE/#12: 제목

### 이슈 제목

ex) [Feature] 제목


참고 : https://github.com/boostcampwm2023/web03-LockFestival
