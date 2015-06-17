# bug
## html
## javascript
1. 当label和input(type=checkbox)关联时，点击label上的元素，会导致它们的父元素触发两次click事件(ps:一次是label触发的，一次是input触发的)。  
    解决办法：1、判断事件源是否是input;2、判断两次click的时间差是否小于100ms(人为点击不会这么快)

# feature