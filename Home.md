# memory
chatbot powered by memory network

## 思路
意图组可以转化成api_call

## 业务部分
业务部分仍然使用意图树来控制

## 需要考虑的问题
1. 识别价格
2. 识别空调匹数等一系列专业数值问题
3. 抽取实体(品类,地点,城市,公共设施等)

## request
* slot: machine_slot, user_slot, product_slot_list
* machine_slot: category, price, brand, TREE
* user_slot: 地点,名字,性别
* product_slot_list: deny_list, keep_list

# memory network trial plan
### label
* category: 空调,手机,水果
* brand: 格力,美的,苹果,三星,华为
* ac_power: NUMBER
* price: NUMBER

### knowledge graph database
* 小米手机note5, 手机, 小米, 1499, 安卓, 中国
* 小米手机红米, 手机, 小米, 1299, 安卓, 中国
* 三星galaxy S7, 手机, 三星, 5999, 安卓, 韩国
* 华为荣耀8, 手机, 华为, 4999, 安卓, 韩国
* 华为P9, 手机, 华为, 3999, 安卓, 韩国
* 苹果iphone6, 手机, 苹果, 5999, iOS, 美国
* 苹果iphone7, 手机, 苹果, 6999, iOS, 美国
* 苹果, 水果


### classes to be predicted
* 空调, 手机, 水果, #brand#, api_call_interactive_search, #ac_power#, update_category, update_brand, update_price, update_ac_power, ask_price, ask_discount, ask_location, api_call_ask_machine_name, list_category, list_brand, list_more_category, list_more_brand

### slot_hierarchy
仍然是树结构

## code_hierarchy
* main.py
* graph
* -- belief_tracker.py
* -- node.py
* -- graph.py
* nn
* -- memory_net.py
* kernel
* -- qa_kernel.py
* -- interactive.py

### code_hierarchy node.py
* value
* required_fields/required_slots
* slot_values_mapper(map slot to values)
* child_value_list(dictionary) 
* - siblings(value): List<Node>
* - sibling_names(value):
* - parent(value): Node
* - list_children_names(max_num, required_only) // show required only children and sample those to the max_num

### code_hierarchy graph.py
* value=ROOT
* node_header(link node value to nodes)
* - node_connected_slots(value)

### belief_tracker.py search_tree_travel
1. start from "ROOT" node
2. give priority to searching direct child node. if it is, move pointer to it. if not, check if posterity. if neither, discard
3. if multiple indirect nodes found, NEXT ROUND, ask parent of these posterity. if parents of these posterity collapse, keep asking!
(see figure) finally determine node.
4. CURRENT_ROUND OR NEXT_ROND, go to 2. plus, if the node is not posterity of current node, move
5. ask all slots util filled. ISSUE api_call

ISSUNE api_call condition: node has more than one required fields, or all children are leaves

# 语料标注规范
## 问题到答案流程图
![alt text](mm.jpg "记忆力")
## 一个标注典型
| question | labels | api_issue | render_template | render_product |
|:-----------|------------:|:------------:|:------------:|:------------:|
| 你好       |         |   api_greeting_search      | 你好 | 
| 我要买空调     |      空调 |    api_request_price | 你要什么价位 |    
| 3000       |        2500-3500 |    api_request_brand | 你要什么品牌     
| 你有什么品牌         |           |      api_list_brand | 我们有美的,格力    
| 美的       |    美的    |    api_request_power |     你家有多大
| 20平米    |     1.5 |   api_call_price:2500-3000,brand:美的,power:1.5 | 为您推荐<product>,目前有<discount> | 为您推荐美的变频空调,目前有满一千减200优惠

# TASK
Task 1: Issuing API calls 

Task 2: Updating API calls Starting by issuing an API call as in Task 1

Task 3: Displaying options Given a user request

Task 4: Providing extra information Given a user request, we sample a restaurant and start the
dialog as if users had agreed to book a table there. 

Task 5: Conducting full dialogs We combine Tasks 1-4 to generate full dialogs just as in Figure 1.
Unlike in Task 3, we keep examples if API calls return at least 1 option instead of 3.

## example
### example -- course
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 我买空调 cls=购物,空调
machine: 什么牌子? request:brand  product_category=空调
user:格力 cls=格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40 cls=1.5(rule_based)
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右 cls=moderate(rule_based)
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
```
### example -- list_product_category
```
user:你好
machine: 你好,可以帮你什么? request:product_category
user: 你们这里有什么卖的? cls=api_call_list_product_category
machine: 我们这里有<xxx>等多种产品
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
```

### example -- list_price
```
user:你好
machine: 你好,可以帮你什么? request:product_category
user: 你们这里有什么卖的? cls=api_call_list_product_category
machine: 我们这里有<xxx>等多种产品
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 你们有什么价位的///有哪些 cls=list_price
machine: 我们有1000-2000,2000-3000,....
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
```

### example3 insert_open_domain
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 你叫什么名字? cls=api_call_greeting_search
machine:我叫xxx
user:我买空调
machine: 我们这里有<xxx>等多种产品
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
```
### example4 update_price
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 你叫什么名字? cls=api_call_greeting_search
machine:我叫xxx
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
user: 太贵了 cls=update_price
machine: 你需要什么价位呢? request:price
user: 2000左右 cls=price:2000
machine: 为您推荐以下产品...xxx
```

### example5 list_more
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 你叫什么名字? cls=api_call_greeting_search
machine:我叫xxx
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
user: 我不要这个 cls=list_more
machine: 还有如下产品xxx
```

### example6 ask_info
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 你叫什么名字? cls=api_call_greeting_search
machine:我叫xxx
user: 我买空调
machine: 什么牌子? request:brand  product_category=空调
user:格力
machine: 您的房间有多大? request: power product_category=空调,brand=格力
user: 40
machine: 价位? request:price product_category=空调,brand=格力, power=1.5
user: 3000左右
machine:为您推荐以下产品...xxxx product_category=空调, brand=格力, power=1.5,price=moderate
user: 在什么地方买 cls=ask_location
machine: 在三楼
user: 贵吗 cls=ask_price
machine: 不贵
user: 有打折吗? cls=ask_discount
machine: 目前没有打折
```

### example7 Ambiguity
```
user:你好 cls=api_call_greeting_search
machine: 你好,可以帮你什么? request:product_category
user: 你叫什么名字? cls=api_call_greeting_search
machine:我叫xxx
user: 苹果在什么地方买 cls=ask_location_苹果
machine:您是买手机还是水果
user: 手机? cls=手机 accumulate=ask_location_苹果,手机
machine: 在三楼买
user:我买梨子 cls=购物,水果
machine: 负一楼超市
```

### example8 other types
```
格力和美的哪个好
2000-3000的空调有哪些
```


