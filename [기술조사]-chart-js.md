# What to do
현재, backend를 통해 날씨와 관련된 데이터를 frontend로 넘겨줄 수 있는 상황
<br>
-> 해당 데이터들을 frontend단에서 보여줘야하며, chart 형식으로 보여줄 수 있도록 해야하는 상황


# What is chart js
js 상에서 여러 chart를 보여줄 수 있도록 해주는 module. vue3에서 사용 가능한가 찾아봤더니, 사용 가능한 것으로 확인됨.
```
//chart js install
$ npm install chart.js

//vue3에서 사용하기 위한 module 또한 install
$ npm i vue-chartjs chart.js
```
>**REF**: https://vue-chartjs.org/guide/#installation

지금 화면 상에 보여줘야 하는 데이터는 아래 세 가지와 같음
- 온도 ex) 22, 25
- 하늘 상태 ex) 코드값
- 강수량 ex) 1, 21

해당 세 가지의 데이터를 보여주기 위한 최적의 chart를 선정해야하는 상황

# Chart forms to be used

1. 온도
    - 온도의 경우, 일종의 시계열 데이터라 생각될 수 있는 데이터이기 때문에 line chart를 사용하는 것이 좋아보임
<img width="588" alt="image" src="https://github.com/Minjae-vincent/teruterubozu/assets/74089849/c4d15433-d4ad-4ccd-8455-78ea265615ed">

2. 하늘 상태
    - 하늘 상태의 경우, 온도와 꽤나 관련이 있을 거라 판단, 넘어오는 코드값을 기준으로 온도 chart에 같이 보여주는 것이 좋아보임

3. 강수량
    - 강수량의 경우, line chart 보단 bar chart를 사용해서 그리는 것이 좋아보임. 다만, 하늘 상태를 나타내는 것과는 달리, 온도 chart와 다른 chart에 보여주는 것이 현재로썬 최선인 것 같음. 모두 같은 chart에 보여주면 좌측에 있는 값을 어떤 걸로 설정해야 하는지 감이 잡히지 않기 때문. 
<img width="597" alt="image" src="https://github.com/Minjae-vincent/teruterubozu/assets/74089849/83e730c7-c7e4-4c4c-b2a9-f0206d54ee50">

