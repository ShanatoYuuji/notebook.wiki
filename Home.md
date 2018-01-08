${fn:escapeXml(mctProduct.name)}


/* 防止javascript 注入攻击 js过滤特殊字符 */
//转义 
function htmlEncodeJQ ( str ) {  
	return $('<span/>').text( str ).html();  
}  
//解析
function htmlDecodeJQ ( str ) {  
	return $('<span/>').html( str ).text();  
} 


@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+8")
时间解决

//表单验证出现在父元素下
errorPlacement: function(error, element) {
	                error.insertAfter(element.parent());
				}
				
				
Spring标签库

//一对多传多个参数
<collection property="mctProjectList" javaType="ArrayList" column="{classifyId=classify_id,minaId=minaId}"  ofType="MctProject" select="selectProjectForClassify">
		

http://www.haorooms.com/

//一次删除多条记录
<insert id="addList">          
        INSERT INTO mhd_package_detail  
            (  
            minaId,
			title,
			label,
			sort,
			products,
			introduction,
			isShow 
             )           
          <foreach collection="mhdPackageDetails" item="item" separator="UNION ALL">  
                SELECT   
                     #{item.minaId},  
                     #{item.title}，
                      #{item.label},  
                     #{item.sort}  
                      #{item.products},  
                     #{item.introduction}，
                      #{item.isShow}
                FROM DUAL  
          </foreach>  
   	 </insert>  
	 
	 layer弹框不居中
	 加上
	 <!DOCTYPE html>
	 标记
	 
js定义全局变量

https://zhuanlan.zhihu.com/p/23134551?refer=evanyou
//效果
http://blog.csdn.net/u012421719/article/details/70889542

http://www.wxapp-union.com/forum-37-1.html

http://holysonll.blog.163.com/blog/static/2141390932013411113333559/

//页面
http://www.briefer.cn/
小程序 image跟view标签上下会有空隙
解决方案 就是可以在image那里设置vertical-align:top/bottom/text-top/text-bottom

原因：图片文字等inline元素默许是跟父级元素的baseline对齐，而baseline又和父级底边有必定间距

//插入语句返回id
https://www.cnblogs.com/panxuejun/p/6180506.html
