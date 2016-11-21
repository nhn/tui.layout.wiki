### 필요 파일들 로드
먼저 레이아웃 컴포넌트에 필요한 파일들을 로드한다.<br>
가장 기본적으로 필요한 파일들은 다음과 같다.
```html
<script type="text/javascript" src="../lib/jquery1.8.3.js"></script>
<script type="text/javascript" src="../lib/code-snippet.js"></script>
<script type="text/javascript" src="../js/layout.js"></script>
```

### HTML 구성
레이아웃 아이템 안으로 들어갈 요소들을 구성한다.<br>
각자 아이디는 고유의 아이디가필요하다.

```html
<!-- lifeStyle section -->
<div id="lifeStyle">
	<div>life Style</div>
</div>

<!-- calendar section -->
<div id="calendar">
	<table>
		<thead>
			<tr>
				<th>mon</th>
				<th>tue</th>
				<th>wed</th>
				<th>thu</th>
				<th>fri</th>
				<th>sat</th>
				<th>sun</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>-</td>
				<td>-</td>
				<td>-</td>
				<td>-</td>
				<td>-</td>
				<td>1</td>
				<td>2</td>
			</tr>
			<tr>
				<td>3</td>
				<td>4</td>
				<td>5</td>
				<td>6</td>
				<td>7</td>
				<td>8</td>
				<td>9</td>
			</tr>
		</tbody>
	</table>
</div>

<!-- weahter section -->
<div id="weather">
	<div class="sunny">맑음</div>
	<div>
		<span>습도 : <em>30%</em></span>
		<strong>풍랑주의보</strong>
	</div>
</div>

<!-- todolist section -->
<div id="todoList">
	<ul>
		<li><input type="checkbox" /> 아침먹고 땡</li>
		<li><input type="checkbox" /> 점심먹고 땡</li>
		<li><input type="checkbox" /> 저녁먹고 땡</li>
	</ul>
</div>

<!-- today's news section -->
<div id="news">
	<ul>
		<li><a href="#">메르스 낙타만 주의하면 됩니다.</a></li>
		<li><a href="#">대통령이 사랑한 낙타</a></li>
		<li><a href="#">과천태생 낙타, 격리수용에 격분하여 청와대로 돌진</a></li>
	</ul>
	<a href="#">더보기</a>
</div>

<!-- layout component root -->
<div id="layout"></div>
```

### 실행코드
각 group 및 그 그룹에 속한 item이 될 요소들의 정보를 담는다.<br>
그룹은
* id : 그룹의 아이디
* ratio : 상위 요소기분 차지하는 비율
* items : 그룹내부 아이템 정보

들을 포함하며, 각그룹에 속한 item은

* id : 아이템 아이디
* contentId: 아이템 엘리먼트가 가진 아이디
* title : 아이템 타이틀바에 보여질 제목
* isClose: 닫혀짐 여부
* isDraggable : 드래그가 가능한지 여부

들을 포함한다.

```javascript
var layout = new ne.component.Layout({
			grouplist: [
				{
					id: 'g1',
					ratio: '50',
					items: [{
						id : 'item-lifeStyle',
						contentId: 'lifeStyle',
						title: "Life Style Seciton",
						isClose: false,
						isDraggable: true
					},
						{
							id : 'item-calendar', // 변경가능
							contentId: 'calendar',
							title: "Calendar Seciton",
							isClose: false,
							isDraggable: true
						},
						{
							id : 'item-todoList', // 변경가능
							contentId: 'todoList',
							title: "TodoList Seciton",
							isClose: false,
							isDraggable: true
						}]
				},
				{
					id: 'g2',
					ratio: '50',
					items: [{
						id : 'item-weather', // 변경가능
						contentId: 'weather',
						title: "Weather Seciton",
						isClose: false,
						isDraggable: true
					},
						{
							id : 'item-news', // 변경가능
							contentId: 'news',
							title: "News Seciton",
							isClose: true,
							isDraggable: true
						}]
				}
			]}, $('#layout'));
```

### 컴포넌트 레이아웃을 적용하기 전 알아야 할 점
* 각자 아이템에 들어가는 컨텐츠는 고유의 아이디를 가지고 있어야 한다.
* 각자 아이템에 사용되는 HTML은 변동이 가능하지만, default로 제공되는 HTML의 {{}} 부분은 보존되어야한다.<br>각자 요소들에 사용되는 기본값은 다음과 같다.
```javascript
var HTML = {
		MOVEBUTTON: '<button class="move-button drag-item-move" data-item="{{item-id}}">move</button>',
		ELEMENT: '<div class="item" data-index="{{number}}"><div class="{{wrapper}}"></div></div>',
		TITLE: '<div class="title"></div>',
		TOGGLEBUTTON: '<button class="toggle-button">toggle</button>',
		GROUP : '<div class="group gp_{{group-id}}" data-group="{{group-id}}"></div>',
		GUIDE: '<div class="item-guide"></div>'
	};
```

### 컴포넌트 사용시 주의사항
컴포넌트는 code-snippet 1.0.2를 사용하고 있다.<br>
레이아웃 컴포넌트는 특성상, 레이아웃 내부에 다른 FE 컴포넌트를 사용하기 좋은구조이다.<br>
이는 **code-snippet 버전 충돌**이 있을수 있음을 의미한다.<br>
(**code-snippet 버전 충돌**의 경우 FE개발팀DL로 버그리포트 바람.)
