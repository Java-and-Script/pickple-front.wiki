<h1>Project</h1>
<h3>칸반보드 양식</h3>

Status | 작업 설명
-- | --
No Status | 아직 할당되지 않은 작업
Todo | 할당이 정해진 할 작업
In Progress | 진행중인 작업
In Review | 작업이 끝나고 PR 리뷰를 기다리는 작업
Merged | Merge 완료된 작업


<h1>Issue</h1>
<h3>Issue 규칙</h3>
<ul>
<li><strong>제목만 작성합니다.</strong></li>
<li><strong>pr 단위와 동일합니다.</strong></li>
</ul>
<h1>Branch</h1>
<h3>Branch 전략</h3>

브랜치명 | 설명
-- | -- 
main | 배포를 위한 브랜치 |  
develop | 개발을 위한 브랜치 |  
feature | 이슈단위 기능 작성을 위한 브랜치 | 
hotfix | 급한 이슈가 생겼을 시 문제를 해결하는 브랜치 |  
refactor | 코드를 리팩토링하는 브랜치 |

<h3>Branch 명명</h3>
<p><strong>feat/#이슈번호-기능명</strong>(길어지면 스네이크케이스)</p>
<p>ex) feat/#11-button-test</p>
<h1>PR</h1>
<h3>pr 템플릿</h3>
<pre><code class="language-jsx">

## ⚙️ PR 타입

- [ ] Feature
- [ ] Hotfix

## ✨ 기능 설명 or 🚨 문제 상황

## 👨‍💻 구현 내용 or 👍 해결 내용

<!-- ## 스크린샷 - UI 관련인 경우 꼭 넣기! -->

<!-- ## 장애물 - 기능 구현 중 있었던 이슈 -->

## 🎯 PR 포인트

<!--리뷰어가 집중했으면 하는 부분 -->

## 📝 참고 사항

<!--특이 사항이나 리뷰어가 알고 있으면 좋을 것 같은 내용 -->

## ❓ 궁금한 점

<!-- ## 이슈 번호 - close -->

<!--## 완료 사항-->

</code></pre>

<h3>pr 규칙</h3>
<ul>
<li><strong>label로 pr 우선순위를 구분합니다.</strong>
<ul>
<li><a href="https://www.notion.so/GitHub-2e5cd5a6c4de4a958a5a6740639a05aa?pvs=21">D-n 룰</a></li>
</ul>
</li>
<li>1<strong>명의 approve를 받아야 merge할 수 있습니다.</strong></li>
</ul>
<h3>pr 단위</h3>
<ul>
<li><strong>페이지 하나는 너무 크다.</strong></li>
<li><strong>300줄 미만으로 작성합니다.</strong>
<ul>
<li>mock 데이터 제외</li>
</ul>
</li>
</ul>
<h1>Code Review</h1>

💡 <strong>코어타임 전 고정 코드 리뷰 시간 갖기(1h)</strong></p>

<h3>P-n rule</h3>
<ul>
<li>
<p><strong>P1: 꼭 반영해주세요 (Request changes)</strong></p>
<p>리뷰어는 PR의 내용이 서비스에 중대한 오류를 발생할 수 있는 가능성을 잠재하고 있는 등 중대한 코드 수정이 반드시 필요하다고 판단되는 경우, P1 태그를 통해 리뷰 요청자에게 수정을 요청합니다. 리뷰 요청자는 p1 태그에 대해 리뷰어의 요청을 반영하거나, 반영할 수 없는 합리적인 의견을 통해 리뷰어를 설득할 수 있어야 합니다.</p>
</li>
<li>
<p><strong>P2: 적극적으로 고려해주세요 (Request changes)</strong></p>
<p>작성자는 P2에 대해 수용하거나 만약 수용할 수 없는 상황이라면 적합한 의견을 들어 토론할 것을 권장합니다.</p>
</li>
<li>
<p><strong>P3: 웬만하면 반영해 주세요 (Comment)</strong></p>
<p>작성자는 P3에 대해 수용하거나 만약 수용할 수 없는 상황이라면 반영할 수 없는 이유를 들어 설명하거나 다음에 반영할 계획을 명시적으로(JIRA 티켓 등으로) 표현할 것을 권장합니다. Request changes 가 아닌 Comment 와 함께 사용됩니다.</p>
</li>
<li>
<p><strong>P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)</strong></p>
<p>작성자는 P4에 대해서는 아무런 의견을 달지 않고 무시해도 괜찮습니다. 해당 의견을 반영하는 게 좋을지 고민해 보는 정도면 충분합니다.</p>
</li>
<li>
<p><strong>P5: 그냥 사소한 의견입니다 (Approve)</strong></p>
<p>작성자는 P5에 대해 아무런 의견을 달지 않고 무시해도 괜찮습니다.</p>
</li>
</ul>
<h3>코드 리뷰 작성 전 참고하기</h3>
<p><a href="https://engineering.linecorp.com/ko/blog/effective-codereview">효과적인 코드 리뷰를 위해서</a></p>
<p><a href="https://techblog.woowahan.com/7152/">공통시스템개발팀 코드 리뷰 문화 개선 이야기 | 우아한형제들 기술블로그</a></p>
<p><a href="https://blog.banksalad.com/tech/banksalad-code-review-culture/">코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드</a></p>
<h1>Merge</h1>
<h3>Merge 전략</h3>
<ul>
<li><strong>feature → develop</strong> : squash &amp; merge</li>
<li><strong>hotfix → develop</strong> : squash &amp; merge</li>
<li><strong>refactor → develop</strong> : rebase &amp; merge</li>
<li><strong>develop → main</strong> : rebase &amp; merge</li>
</ul>
<h1>Label</h1>
<ul>
<li><strong>긴급, 기능, 버그, 리팩토링</strong></li>
<li><strong>D-n 룰</strong>
<ul>
<li>
<p>긴급한 수정사항으로 바로 리뷰해 주세요. 앱의 오류로 인해 장애가 발생하거나, 빌드가 되지 않는 등 긴급 이슈가 발생할 때 사용합니다.</p>
</li>
<li>
<p>D-N (Within N days)</p>
<p>“Working Day 기준으로 N일 이내에 리뷰해 주세요”</p>
</li>
</ul>
</li>
</ul>
<h1>Commit</h1>
<h3>Commit 컨벤션</h3>

```
feat: #1 xxx 기능 추가
fix: #2 xxx 기능 수정
docs: #3 xxx 문서 수정
style: #4 xxx 코드 수정
refactor: #5 xxx 기능 수정
chore: #6 xxx 버전 수정
design: #7 xxx 페이지 수정
```

### Commit 단위
1 commit 1 action을 지향합니다.
최대한 작은 단위로 커밋하려고 노력합시다.