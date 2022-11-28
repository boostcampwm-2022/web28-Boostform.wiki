<html>
<body>
<!--StartFragment--><h2>時務二十八條</h2>
<h2>프로젝트 소개</h2>
<ul>
<li>Google Forms 클론 코딩</li>
</ul>
<h2>배경 (Background)</h2>
<ul>
<li>Google Forms는 상당히 많은 기능들을 제공하지만 설문조사에 필수적으로 요구되는 기능들은 많지 않고 구현 난이도가 적절하다</li>
<li>필수기능들을 구현하고나서 추가적으로 도전해볼 기능들이 다양하다고 생각해 프로젝트를 진행함에 수월하다</li>
<li>비정형 데이터 구조 관리 방법에 대한 학습</li>
<li>설문지 응답에 대한 트래픽이 발생하는 상황에서 서버의 부하 관리 경험</li>
</ul>
<p><a href="https://www.figma.com/file/sywCENjtG6eLJKRrmzOtBi/web28?node-id=0%3A1"><a href="https://www.figma.com/file/sywCENjtG6eLJKRrmzOtBi/web28?node-id=0%3A1">https://www.figma.com/file/sywCENjtG6eLJKRrmzOtBi/web28?node-id=0%3A1</a></a></p>
<h2>프로젝트 목표</h2>
<ul>
<li><strong>설문조사를 위한 필수적 기능들을 모두 구현</strong>
<ul>
<li>설문조사를 만들 수 있다.</li>
<li>설문조사를 제공할 수 있다.</li>
<li>설문조사 결과를 확인 할 수 있다.</li>
</ul>
</li>
<li>설문조사에 대한 동시 응답자가 몰리는 경우를 대비하여 스트레스 테스트를 진행</li>
<li>백엔드에서 할 수 있는 다양한 개선 방안을 찾고 시도하며 대용량 트래픽 처리에 대한 경험</li>
</ul>
<h2>계획 변경</h2>


기존 계획 | 변경된 계획
-- | --
Week3 |  
• 설문조사 작성 페이지 |  
• 설문조사 응답 페이지 |  
Week3 |  
• 설문조사 작성 페이지 - FE/BE |  
• 설문조사 응답 페이지 - BE |  
• 설문조사 결과 페이지 - BE |  
• 설문조사 게시판 - BE |  
Week4 |  
• 설문조사 결과 페이지 |  
• 게시판 구현 시도 |  
• 설문조사 게시판 | Week4
• 설문조사 응답 페이지 - FE |  
• 설문조사 게시판 - FE |  
• 스트레스 테스트 |  
Week5 |  
• 스트레스 테스트 |  
• 백엔드 성능 개선 |  
• 스트레스 테스트 및 로드 밸런싱 구현 | Week5
• 스트레스 테스트 |  
• 백엔드 성능 개선 |  


<pre><code>◦ 캐싱
◦ 로드 벨런싱
◦ 메시지 큐
◦ DB 분산 |
</code></pre>
<h2>현재 아키텍처</h2>
<img src="https://user-images.githubusercontent.com/96734037/204222611-a79374a7-1af7-471d-8746-f9a840b1abe7.png" />

<h3>스트레스 테스트</h3>
<ul>
<li>
<p>아틸러리 사용</p>
</li>
<li>
<p>시나리오</p>
<pre><code class="language-json">{
  &quot;config&quot;: {
    &quot;target&quot;: &quot;&lt;http://localhost:8080&gt;&quot;,
    &quot;phases&quot;: [
      {
        # 10초동안 초마다 1개의 요청을 보냄
        &quot;name&quot;: &quot;phase1&quot;,
        &quot;duration&quot;: 10,
        &quot;arrivalRate&quot;: 1
      },
      {
        # 4초동안 4개까지 요청을 점진적으로 증가시킴
        &quot;name&quot;: &quot;phase2&quot;,
        &quot;duration&quot;: 4,
        &quot;rampTo&quot;: 4
      }
    ],
    &quot;payload&quot;: {
      &quot;path&quot;: &quot;options.csv&quot;,
      &quot;fields&quot;: [&quot;question1&quot;, &quot;question2&quot;, &quot;question3&quot;]
    },
    &quot;variables&quot;: {
      &quot;formId&quot;: &quot;637e2d988defe2cc0404ff2c&quot;
    }
  },
  &quot;scenarios&quot;: [
    {
      &quot;name&quot;: &quot;Response and update&quot;,
      &quot;flow&quot;: [
        {
          # 설문지 페이지 요청
          &quot;get&quot;: { 
            &quot;url&quot;: &quot;/api/responses/{{formId}}/response-page&quot;
          }
        },
        { 
          # 10초 대기
          &quot;think&quot;: 10
        },
        {
          # 설문지 응답 제출
          &quot;post&quot;: {
            &quot;url&quot;: &quot;/api/responses/{{formId}}&quot;,
            &quot;json&quot;: {
              &quot;answerList&quot;: [
                {
                  &quot;questionId&quot;: 1,
                  &quot;answer&quot;: [&quot;{{question1}}&quot;]
                },
                {
                  &quot;questionId&quot;: 2,
                  &quot;answer&quot;: [&quot;{{question2}}&quot;]
                },
                {
                  &quot;questionId&quot;: 3,
                  &quot;answer&quot;: [&quot;{{question3}}&quot;]
                }
              ]
            },
            &quot;capture&quot;: [
              {
                &quot;json&quot;: &quot;$.responseId&quot;,
                &quot;as&quot;: &quot;responseId&quot;
              }
            ]
          }
        },
        {
          # 설문지 수정을 위해 이전에 작성한 응답 가져오기
          &quot;get&quot;: {
            &quot;url&quot;: &quot;/api/responses/{{formId}}/{{responseId}}&quot;
          }
        },
        {
          # 5초 대기
          &quot;think&quot;: 5
        },
        {
          # 설문지 수정 요청
          &quot;patch&quot;: {
            &quot;url&quot;: &quot;/api/responses/{{formId}}/{{responseId}}&quot;,
            &quot;json&quot;: {
              &quot;answerList&quot;: [
                {
                  &quot;questionId&quot;: 1,
                  &quot;answer&quot;: [&quot;{{question1}}&quot;]
                },
                {
                  &quot;questionId&quot;: 2,
                  &quot;answer&quot;: [&quot;{{question2}}&quot;]
                },
                {
                  &quot;questionId&quot;: 3,
                  &quot;answer&quot;: [&quot;{{question3}}&quot;]
                }
              ]
            }
          }
        }
      ]
    }
  ]
}
</code></pre>
</li>
</ul>
<h2>이번주 이슈</h2>
<ul>
<li>변수명 변경 (formID ⇒ formId)
<ul>
<li>구현 전에 변수명을 정확하게 정하자</li>
</ul>
</li>
<li>응답 json 형식 지정하기</li>
</ul>
<ol>
<li>chart.js 데이터 형식에 맞게</li>
</ol>
<pre><code class="language-json">{
	total_res_cnt: 전체 응답자,
  응답 받기: on/off
	result: [
		{
			type: checkbox or multiple,
		  title: 좋아하는 동물?
		  answer: [고양이, 호랑이, 사자 ...],
		  count: [3, 6, 8 ...],
		  res_cnt: 응답 개수
		},
		{
		  type: 서술형,
		  title: 취미?,
		  answer: [답1, 답2, 답3, ...],
			count: []
		  res_cnt: 응답 개수
		}
	]
}
</code></pre>
<ol>
<li>api 사용하는 사람이 보기 좋게</li>
</ol>
<pre><code class="language-json">{	
	totalResCnt: 전체 응답자,
  acceptResponse: on/off,
	result: [
		{
		  type: 'checkbox',
		  title: '좋아하는 동물',
		  resCnt: 3,
		  answers: {
		   호랑이: 1,
		   사자: 1,
		   고양이: 1
		   }
		},
		{
		  질문타입: 'multiple',
		  질문제목:  '좋아하는 동물',
		  응답자수: 3,
		  답: {
		    호랑이: 2,
		    사자: 1,
		    고양이: 2
		  }
		},
		{
		  질문타입: 'paragraph',
		  질문제목: '좋아하는 동물',
		  응답자수: 4,
		  답: {
		    호랑이: 2,
		    사자: 1,
		    고양이: 2
		  }
		}
	]
}
</code></pre>
<p><strong>최종적으로 2번이 선택되었다.</strong></p>
<h2>이번주 구현</h2>
<ul>
<li>배포 링크: <a href="http://101.101.208.135:3000/"><a href="http://101.101.208.135:3000/">http://101.101.208.135:3000/</a></a></li>
<li>Client
<ul>
<li>설문조사 만들기 페이지</li>
</ul>
</li>
<li>Server
<ul>
<li>필수적인 api 구현 완료</li>
</ul>
</li>
</ul>
<h3>다음 주 목표</h3>
<ul>
<li>서버 터트리기</li>
</ul>
<!--EndFragment-->
</body>
</html>