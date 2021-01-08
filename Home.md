# 🌈Welcome to the 17wanxiaoCheckin-Actions wiki!

## ❄一、健康打卡

健康打卡目前我发现的一共分为两种界面的样式：

1. <a href='https://cdn.jsdelivr.net/gh/LingSiKi/images/img/第一类健康打卡.png' target='_blank'>第一类健康打卡</a>
2. <a href='https://cdn.jsdelivr.net/gh/LingSiKi/images/img/第二类健康打卡.png' target='_blank'>第二类健康打卡</a>

由于两种打卡的获取数据及打卡方式差距大，且未找到获取当前用户健康打卡模板的方法，因此有时需要修改代码

### 🔥第一类健康打卡

1. 获取打卡数据函数为 --> [get_post_json(jsons)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L28)
2. 健康打卡函数为 --> [healthy_check_in(token, post_dict)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L163)


### 🔥第二类健康打卡

1. 获取打卡数据函数为 --> [get_recall_data(token)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L141)
2. 健康打卡函数为 --> [receive_check_in(token, custom_id, post_dict)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L71)

### 🤺健康打卡常见问题汇总

**1、提交的部分数据未填写，如何填写对应的数据？**

打开 17wanxiao.py 修改部分代码，去掉对应注释（选中代码，使用 ctrl + / 去掉注释）（敲重点，不然就语法错误，实在还是错误，复制下面代码粘贴覆盖对应位置再修改即可）。
此方法修改的只有 json 字段，因此下面的 message 仍为会为 None，并没关系 [#27](https://github.com/ReaJason/17wanxiaoCheckin-Actions/issues/27)。

```python
# 获取第一类健康打卡的参数
json1 = {"businessType": "epmpics",
         "jsonData": {"templateid": "pneumonia", "token": token},
         "method": "userComeApp"}
post_dict = get_post_json(json1)

if post_dict:
    # 第一类健康打卡
    # print(post_dict)

    # 修改温度等参数
    for j in post_dict['updatainfo']:  # 这里获取打卡json字段的打卡信息，微信推送的json字段
        if j['propertyname'] == 'temperature':  # 找到propertyname为temperature的字段
            j['value'] = '36.2'  # 由于原先为null，这里直接设置36.2（根据自己学校打卡选项来）
        if j['propertyname'] == '举一反三即可':
            j['value'] = '举一反三即可'

    # 修改地址，依照自己完美校园，查一下地址即可
    post_dict['areaStr'] = '{"streetNumber":"89号","street":"建设东路","district":"","city":"新乡市","province":"河南省",' \
                           '"town":"","pois":"河南师范大学(东区)","lng":113.91572178314209,' \
                           '"lat":35.327695868943984,"address":"牧野区建设东路89号河南师范大学(东区)","text":"河南省-新乡市",' \
                           '"code":""} '
    healthy_check_dict = healthy_check_in(token, post_dict)
    check_dict_list.append(healthy_check_dict)
else:
    # 获取第二类健康打卡参数
    post_dict = get_recall_data(token)
    # 第二类健康打卡
    healthy_check_dict = receive_check_in(token, custom_id_dict['customerId'], post_dict)
    check_dict_list.append(healthy_check_dict)
```

**2、健康打卡数据很奇怪，我们是第二类健康打卡，但是还是打的第一类健康打卡？**

由于没有获取哪一类的方法，所以第二类健康打卡的兄弟出现这个情况需要自己修改一下代码，将第一类健康打卡的代码全部注释，把第二类健康打卡缩进取消。[#35](https://github.com/ReaJason/17wanxiaoCheckin-Actions/issues/35)。

```python
# # 获取第一类健康打卡的参数
# json1 = {"businessType": "epmpics",
#          "jsonData": {"templateid": "pneumonia", "token": token},
#          "method": "userComeApp"}
# post_dict = get_post_json(json1)
# 
# if post_dict:
#     # 第一类健康打卡
#     # print(post_dict)
# 
#     # 修改温度等参数
#     for j in post_dict['updatainfo']:  # 这里获取打卡json字段的打卡信息，微信推送的json字段
#         if j['propertyname'] == 'temperature':  # 找到propertyname为temperature的字段
#             j['value'] = '36.2'  # 由于原先为null，这里直接设置36.2（根据自己学校打卡选项来）
#         if j['propertyname'] == '举一反三即可':
#             j['value'] = '举一反三即可'
# 
#     # 修改地址，依照自己完美校园，查一下地址即可
#     post_dict['areaStr'] = '{"streetNumber":"89号","street":"建设东路","district":"","city":"新乡市","province":"河南省",' \
#                            '"town":"","pois":"河南师范大学(东区)","lng":113.91572178314209,' \
#                            '"lat":35.327695868943984,"address":"牧野区建设东路89号河南师范大学(东区)","text":"河南省-新乡市",' \
#                            '"code":""} '
#     healthy_check_dict = healthy_check_in(token, post_dict)
#     check_dict_list.append(healthy_check_dict)
# else:
# 获取第二类健康打卡参数
post_dict = get_recall_data(token)
# 第二类健康打卡
healthy_check_dict = receive_check_in(token, custom_id_dict['customerId'], post_dict)
check_dict_list.append(healthy_check_dict)
```

**3、第二类健康打卡，显示成功打卡了，但是手机仍然显示今日无变化一键打卡？**

请加入自己打卡位置的经纬度，不然那边服务器不知道位置，无法获取你的打卡信息 [#24](https://github.com/ReaJason/17wanxiaoCheckin-Actions/issues/24)。

```python
"longitude": "",  # 请在此处填写需要打卡位置的longitude
"latitude": "",  # 请在此处填写需要打卡位置的latitude
```

**4、deptid获取不到，TypeError：'NoneType' object is not subscriptable，报错裂开？**

首先先手机正确填写所有信息打一次卡，然后运行一次脚本，看能不能获取到，如果获取不到那就改代码。

抓包获取自己的打卡信息，修改17wanxiao.py里面的get_post_json函数下面的代码。

```python
 post_dict = {
            "areaStr": data['areaStr'],
            "deptStr": data['deptStr'],
            "deptid": data['deptStr']['deptid'],
            "customerid": data['customerid'],
            "userid": data['userid'],
            "username": data['username'],
            "stuNo": data['stuNo'],
            "phonenum": data['phonenum'],
            "templateid": data['templateid'],
            "updatainfo": [{"propertyname": i["propertyname"], "value": i["value"]} for i in
                           data['cusTemplateRelations']],
            "checkbox": [{"description": i["decription"], "value": i["value"]} for i in
                         data['cusTemplateRelations']],
        }
```
修改为：（一共修改五处），格式具体参考 [此处](https://github.com/JasperGan-gyc/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L41)。

```python
 post_dict = {
            "areaStr": 你抓取的areaStr,   # 修改第一处
            "deptStr": 你抓取的deptStr,  # 修改第二处
            "deptid":  你抓取的deptid,   # 修改第三处
            "customerid": data['customerid'],
            "userid": data['userid'],
            "username": data['username'],
            "stuNo": 你抓取的stuNo,   # 修改第四处
            "phonenum": data['phonenum'],
            "templateid": data['templateid'],
            "updatainfo": 你抓取的updatainfo,   # 修改第五处
            "checkbox": [{"description": i["decription"], "value": i["value"]} for i in
                         data['cusTemplateRelations']],
        }
```
**5、我们学校数据很多都获取不了，数据也不对，怎么办？**

自己抓包，根据上面的一些提示，修改代码

**6、我们打卡感觉差别好大，我没辙了，请求适配！**

加群（在 issue 里面），或者 email给我你的账号信息

## ❄二、校内打卡

校内打卡部分学校有，部分学校没有，每个学校的校内打卡基本都不一样，有的只需要上午打一次，有点上午和下午两次，

而有的一天三次，不过能获取校内打卡模板id基本没什么差错。

### 🔥打卡流程及函数

1. 获取校内打卡模板id函数为 --> [get_custom_id(token)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L332)
2. 根据模板id获取校内打卡具体id函数为 --> [get_id_list(token, custom_id)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L356)
3. 获取打卡数据函数为 --> [get_post_json(jsons)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L28)
4. 校内打卡函数 --> [campus_check_in(username, token, post_dict, id)](https://github.com/ReaJason/17wanxiaoCheckin-Actions/blob/master/17wanxiao.py#L194)

### 🤺校内打卡常见问题汇总

**1、校内打卡老是不在业务时间，或者无法打卡？**

由于使用了获取了时间的函数，可能你们要求打卡时间和设置不一样，可自行修改。

```python
def get_ap():
    now_time = datetime.datetime.now() + datetime.timedelta(hours=8)
    am = 0 <= now_time.hour < 12
    pm = 12 <= now_time.hour < 17
    ev = 17 <= now_time.hour <= 23
    return [am, pm, ev]
```

如果没有进行校内打卡，可尝试更换获取校内打卡模板id的接口。 [#25](https://github.com/ReaJason/17wanxiaoCheckin-Actions/issues/25)

### 💫赞赏
 
如果你觉得有帮到你的话，欢迎给我打赏一杯奶茶~~

<img src="https://cdn.jsdelivr.net/gh/ReaJason/17wanxiaoCheckin-Actions/Pictures/支付宝.jpg" width="300"/><img src="https://cdn.jsdelivr.net/gh/ReaJason/17wanxiaoCheckin-Actions/Pictures/微信.png" width="300"/>