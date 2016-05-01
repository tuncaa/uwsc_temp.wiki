## amazon kindleをフックしてprtscrをクリックする

COUNT = INPUT("カウンタ")

//kindleをフック

ACW(GETID("-Kindle for PC","QWidget"),-1088,-848,1096,1896,0)
BTN(LEFT,CLICK,-707,491,300)

//最初のページに飛ばす

BTN(LEFT,CLICK,-773,-761,578)
sleep(2)
BTN(LEFT,CLICK,-781,-638,187)
sleep(2)

//表紙を飛ばして1ページめへ

KBD(VK_DOWN,CLICK,500)
sleep(0.5)

//繰り返し処理

for a = 1 to COUNT
KBD(VK_SNAPSHOT,CLICK,500)
sleep(3)
KBD(VK_DOWN,CLICK,500)
sleep(0.5)

next

