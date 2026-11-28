Web Site와 Web PageWeb Site란?웹사이트는 인터넷에 공개된 여러 웹페이지의 집합입니다.

브라우저를 통해 접속하며, 정보 제공이나 서비스 이용 등 다양한 목적으로 사용됩니다.구성 요소:
홈페이지 (메인 페이지)
하위 페이지들
공통 요소 (헤더, 푸터, 메뉴)
간단히 말해, 여러 웹페이지가 모여 하나의 사이트처럼 보이는 것입니다.Web Page 언어 (HTML)HTML은 웹페이지의 구조를 만드는 기본 언어입니다.

제목, 문단, 이미지, 링크 등을 정의합니다.HTML<!DOCTYPE html>
<html>
<head>
    <title>나의 첫 웹페이지</title>
</head>
<body>
    <h1>안녕하세요!</h1>
    <p>이것은 HTML로 만든 웹페이지입니다.</p>
    <a href="https://github.com">깃허브로 이동</a>
</body>
</html>주요 태그:
<h1> : 제목
<p> : 문단
<a> : 링크
<img> : 이미지
HTML만으로 기본 페이지는 만들 수 있지만, 디자인이나 동작을 넣으려면 추가 기술이 필요합니다.Web Page의 작동 (JavaScript)JavaScript는 웹페이지에 동작을 추가하는 언어입니다.

HTML이 구조를, CSS가 디자인을 담당한다면, JavaScript는 사용자와 상호작용하는 기능을 만듭니다.활용 예시:
버튼 클릭 시 내용 변경
계산기 만들기
입력값 실시간 표시
간단한 게임
HTML 파일 안에 직접 작성하거나 별도 .js 파일로 분리해서 사용할 수 있습니다.계산기 Web Page 만들기HTML과 JavaScript로 간단한 계산기를 만들어 보겠습니다.HTML<!DOCTYPE html>
<html>
<head>
    <title>간단한 계산기</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; }
        input, button { font-size: 18px; margin: 5px; padding: 8px; }
    </style>
</head>
<body>
    <h1>간단한 계산기</h1>
    
    <input type="number" id="num1" placeholder="첫 번째 숫자">
    <input type="number" id="num2" placeholder="두 번째 숫자">
    
    <br><br>
    
    <button onclick="calculate('+')">더하기</button>
    <button onclick="calculate('-')">빼기</button>
    <button onclick="calculate('*')">곱하기</button>
    <button onclick="calculate('/')">나누기</button>
    
    <h2 id="result">결과가 여기에 표시됩니다</h2>

    <script>
        function calculate(operator) {
            const num1 = Number(document.getElementById('num1').value);
            const num2 = Number(document.getElementById('num2').value);
            let result;

            if (operator === '+') result = num1 + num2;
            else if (operator === '-') result = num1 - num2;
            else if (operator === '*') result = num1 * num2;
            else if (operator === '/') result = num1 / num2;

            document.getElementById('result').innerText = `결과: ${result}`;
        }
    </script>
</body>
</html>이 코드를 .html 파일로 저장 후 브라우저에서 열면 계산기가 동작합니다.정리

구분역할기술구조웹페이지 뼈대HTML디자인꾸미기CSS동작사용자 상호작용JavaScript웹사이트여러 페이지의 집합-