1. 对象与资源的区别与联系 
对象出现在游戏的场景中，是资源整合的具体表现。一般有玩家、敌人、环境、摄像机等非实体虚拟父类，但子类常为游戏内的实体；
资源可以被多个对象使用，有些可作为模板被实例化成游戏中具体的对象。一般包含对象、材质、场景、声音、预设、贴图、脚本、动作等子文件夹，通常可进一步划分。

2. 下载几个游戏案例，分别总结资源、对象组织的结构（指资源的目录组织结构与游戏对象树的层次结构）
Assert资源目录：Scripts存放脚本代码，Prefabs存放预制，Textures/Icons存放小图标，，audio存放音频，animation存放动画，art存放美术用件，scence/environment存放环境对象。
游戏对象目录：environment存放环境对象，player存放人物，goal存放终点，其他的交互对象与上述文件夹同级。

3. 编写一个代码，使用 debug 语句来验证 MonoBehaviour 基本行为或事件触发的条件
测试代码如下：
``` 
using System.Collections;  
using System.Collections.Generic;  
using UnityEngine;  
  
public class Test : MonoBehaviour {  
    void Awake() {  
        Debug.Log ("In Awake!");  
    }  
  
    void Start () {  
        Debug.Log ("In Awake!");  
    }  
          
    void Update () {  
        Debug.Log ("In Update!");  
    }  
  
    void FixedUpdate() {  
        Debug.Log ("In FixedUpdate!");  
    }  
  
    void LateUpdate() {  
        Debug.Log ("In LateUpdate!");  
    }  
  
    void OnGUI() {  
        Debug.Log ("In OnGUI!");  
    }  
  
    void OnDisable() {  
        Debug.Log ("In OnDisable!");  
    }  
  
    void OnEnable() {  
        Debug.Log ("In OnEnable!");  
    }  
}  
``` 
Console中的显示：  
![](https://raw.githubusercontent.com/Breeze16/Homework/master/pictures/2345_image_file_copy_1.jpg)

4. 查找脚本手册，了解 GameObject，Transform，Component 对象
GameObject:游戏对象，包含了Component;Transform:Component的一种。任意GameObject均包含Transform,但也可能包含其他Component。
下面是uml图：
![](https://github.com/Breeze16/Homework/blob/master/pictures/2345_image_file_copy_3.jpg?raw=true)

5. 整理相关学习资料，编写简单代码验证以下技术的实现  
通过名字查找：``` public static GameObject Find(string name)  ```  
通过标签查找单个对象：``` public static GameObject FindWithTag(string tag)  ```  
通过标签查找多个对象：``` public static GameObject[] FindGameObjectsWithTag(string tag)  ``` 

添加子对象   
``` 
public static GameObect CreatePrimitive(PrimitiveTypetype)
``` 
遍历对象树  
``` 
foreach (Transform child in transform) {  
         Debug.Log(child.gameObject.name);  
}
``` 
清除所有子对象   
``` 
foreach (Transform child in transform) {  
       Destroy(child.gameObject);  
}
``` 
6. 资源预设（Prefabs）与 对象克隆 (clone)
（1）预设（Prefabs）有什么好处？
     预设就像一个模板，可以通过这个模板创建属性相同的多个对象，而预设与以他为模板的其他对象存在级联约束，预设的Component发生变化，以他为模板的其他对象也一起跟着变化。在批量处理当面比较方便使用。  
（2）预设与对象克隆 (clone or copy or Instantiate of Unity Object) 关系？
     克隆需要场景中有被克隆对象，而预设不用。对象克隆不会受克隆对象本体的影响，克隆成功后二者独立存在。  
（3）制作 table 预制，写一段代码将 table 预制资源实例化成游戏对象  
``` GameObject myTable=(GameObject)Instantiate(table.gameObject);``` 

7. 尝试解释组合模式（Composite Pattern / 一种设计模式）。使用 BroadcastMessage() 方法
组合模式将对象组合成树形结构来表现”部分-整体“的层次结构，使得客户以一致的方式处理单个对象以及对象的组合。关键点在于简单对象和复合对象必须实现相同的接口。  
子类对象方法：
``` 
void recallMessage() {    
         print("Hello!");    
 } 
``` 
父类对象方法：
``` 
void Start () {    
         this.BroadcastMessage("recallMessage");    
 }  
``` 

8. 井字棋小游戏
