Welcome to the javascript wiki!

工作中的一些javascript总结 ：
//添加（复制）、删除 当前行 
//使用方式 onclick="del_item(this)" ,onclick="add_item(this)" 

	function del_item(tmp){
		if(window.confirm('你确定要删除本行吗？')){
			$(tmp).parent().parent().remove();
		}
	}
	function add_item(tmp){
		var tmp1 = $(tmp).parent().parent();
		tmp1.parent().append(tmp1.prop("outerHTML"));
		return false;
	}
例：<!--<table>
       <tr><td>test</td>
           <td><a onclick = "add_item(this)";>添加</a>
           <a onclick = "del_item(this)">删除</a> </td>
       </tr>
</table>-->

	