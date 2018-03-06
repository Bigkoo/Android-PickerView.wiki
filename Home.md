
## 介绍
Android-PickerView是一款仿iOS的PickerView控件，带有3D圆弧效果，并封装了时间选择和选项选择这两种选择器，详细特性如下：

#### WheelView —— 基础控件

* 带有3D圆弧效果。
* 支持文字、颜色、大小设置。
* 支持背景颜色设置。
* 支持item的分隔线设置。
* 支持item间距设置。
* 支持设置是否循环。

#### OptionsPickerView —— 选项选择器

* 支持一、二、三级联动数据。
* 支持一、二、三级不联动数据。
* 支持自定义布局。
* 支持自定义标题栏。
* 支持“省，市，区”等选项的单位（label）显示、隐藏和自定义。
* 支持dialog 模式显示。
* 支持自定义设置容器。

#### TimePickerView  —— 时间选择器
* 支持选择年、月、日的范围。
* 支持年月日时分秒显示。
* 支持设置当前默认时间。
* 支持自定义布局。
* 支持自定义标题栏。
* 支持“年，月，日，时，分，秒”等选项的单位（label）显示、隐藏和自定义。
* 支持dialog 模式显示。
* 支持自定义设置容器。

其中，WheelView 可在XML布局中直接引用：
```java
<com.bigkoo.pickerview.lib.WheelView
            android:id="@+id/wv_options"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" />
```
OptionsPickerView 以及 TimePickerView  可参考说明文档 或 demo里的示例。


#### [常见问题->](https://github.com/Bigkoo/Android-PickerView/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

#### [说明文档 3.x版 ->](https://github.com/Bigkoo/Android-PickerView/wiki/%E4%B8%AD%E6%96%87%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3%EF%BC%883.x%E7%89%88%EF%BC%89)

#### [3.x版本示例代码 ->](https://github.com/Bigkoo/Android-PickerView/blob/master/app/src/main/java/com/bigkoo/pickerviewdemo/MainActivity.java)

#### saiwu-bigkoo 吴哥[旧版本（2.x/1.x版）中文说明文档](https://github.com/Bigkoo/Android-PickerView/wiki/%E6%97%A7%E9%A1%B9%E7%9B%AE%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3%EF%BC%88old-version-1.x-2.x%E7%89%88%E6%9C%AC%EF%BC%89)
</br>

#### 农历请移步该分支：[lunar3.x](https://github.com/Bigkoo/Android-PickerView/tree/lunar3.x) ，后续4.x版本会上传到Jcenter库，目前若有需要请通过Module引入。

使用
```java
allprojects {
		repositories {
			...
			maven { url 'https://www.jitpack.io' }
		}
	}

dependencies {
	        compile 'com.github.JuniuTrade:Android-PickerView:V1.0'
	}
```



