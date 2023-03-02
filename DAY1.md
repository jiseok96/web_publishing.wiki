# JavaScript의 특징
- 웹 브라우저가 읽고 실행되는 언어</li>
- 보안성이 없음
        - 개발자보기 하면 다 볼 수 있음 (클라이언트 단에서 만들어진 것이니까)
- html 내에 작성
   - 표현: html, 디자인: CSS, 동작: javaScript</li>
   - 적용 방법은 CSS와 동일 (크게 2가지)
            - html 문서 안에 작성하거나</li>
            - html 에서 css 파을을 불러오거나
            - 적용 예시
                 - 내부 스크립트: script type="text/javascript"</li>
                 - 외부 스크립트: script type="text/javascript" src="이름.js"
- 대소문자의 구분 엄격 (aaa AAA)</li>
   - 대소문자 구분 : html 구분 안함/ CSS 구분 안함(클래스, 아이디는 구분)/ JavaScript는 구분함

## Server / client 개념
   - 서버에서 동작되는 대표적인 언어: <b>jsp, php, asp
   - 클라이언트에서 동작되는 대표적인 언어: <b>html, css, js


## CSS 와 JavaScript 의 차이점
   - CSS 는 head에 정의하지만, JavaScript는 상관 없음</li>
   - CSS 는 외부스크립트 가져올 때 link 사용, JavaScript는 내부, 외부 스크립트 둘다 script로 사용

# 실습1 : 내부스크립트 실행, 외부 스크립트 실행(inScript, outScript)

## HTML 과 JavaScript
    - 공통점 : 한 줄씩 차례대로 실행된다 (inScript.html 파일 실행해보면, window.alert 하고 나서 document.write 실행 
    - 차이점 : 연산 능력이 있다. HTML 1+1 = 1+1 , javaScript 1+1 = 2

## JavaScript에서 HTML 태그를 사용할 수 있다?</h2>
        <p>일부는 가능하다!</p>

## 과제 1 

    - JavaScript 에서 사용되는 자료형 알아오자 </li>
        - 01_자바스크립트_자료형_본인이름
        - 02_자바스크립트_연산자_본인이름.hwp

    <h2> 자료형(Data Type)</h2>
        <p> 연산에 사용되는 값의 종류</p>
        <p> *상수 : 값이 정해져 있는 형식</p>
        <ul>
            <li>1. 정수 : 음수, 소수를 제외한 양의 실수 / 8진수, 16진수 포함</li>
            <li>2. 실수 : 실제 사용 가능한 모든 수 </li>
            <li>3. 문자형 상수(String) : 일반적인 텍스트 / "" 사용 