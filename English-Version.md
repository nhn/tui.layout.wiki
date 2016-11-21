### Load all required files
All of the required files should be loaded first.
```html
...
<script type="text/javascript" src="../lib/jquery1.8.3.js"></script>
<script type="text/javascript" src="../lib/code-snippet.js"></script>
<script type="text/javascript" src="../js/layout.js"></script>
...
```

### HTML structure
```javascript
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
    <div class="sunny">Clean</div>
    <div>
        <span>Humid : <em>30%</em></span>
        <strong>Wind</strong>
    </div>
</div>

<!-- todolist section -->
<div id="todoList">
    <ul>
        <li><input type="checkbox" /> Breakfast</li>
        <li><input type="checkbox" /> Lunch</li>
        <li><input type="checkbox" /> Dinner</li>
    </ul>
</div>

<!-- today's news section -->
<div id="news">
    <ul>
        <li><a href="#">News1</a></li>
        <li><a href="#">News2</a></li>
        <li><a href="#">News3</a></li>
    </ul>
    <a href="#">more</a>
</div>

<!-- layout component root -->
<div id="layout"></div>
```

Make html structure. Each layout item have to have ID.

### Apply layout component

#### Each group and child item options.

* Group
|Name|Description|
| ---- | ---- |
| id | The group ID |
| ratio | Group ratio |
| items | The items that group include |

* Item

|Name|Description|
| ---- | ---- |
| id | The item ID |
| contentId | The content ID |
| title | The layout item title |
| isClose | Whether the item close defualt |
| isDraggable | Whether the item draggable |


```javascript
var layout = new tui.component.Layout({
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


### You have to know before apply layout component

* The contents have to have ID.
* The '{{}}' must exist in template.

```html
var HTML = {
        MOVEBUTTON: '<button class="move-button drag-item-move" data-item="{{item-id}}">move</button>',
        ELEMENT: '<div class="item" data-index="{{number}}"><div class="{{wrapper}}"></div></div>',
        TITLE: '<div class="title"></div>',
        TOGGLEBUTTON: '<button class="toggle-button">toggle</button>',
        GROUP : '<div class="group gp_{{group-id}}" data-group="{{group-id}}"></div>',
        GUIDE: '<div class="item-guide"></div>'
    };
```

### Notices
This component can be applied with the other FE component.<br>
Every FE component have dependency with code-snippet. <br>
So you have to check the code-snippet version.


