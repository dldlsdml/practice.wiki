[pyautogui]
# 패키지 임포트
import pyautogui as pg 

# 현재 마우스 위치 좌표로 가져 오기
x, y = pg.position() 

#괄호 안에 있는 좌표로 마우스 이동하기
pg.moveto(100, 125)

#마우스 클릭
pg.click()

#1초 간격 두고 3번 클릭하기
pyautogui.click(clicks=3, interval=1)
_키입력과 키입력 명령을 연속으로 실행 할 경우 너무 빠르게 입력이 되어 실제로 동작하여 입력이 안되는 문제가 있음. 이럴 때는 명령 사이에 sleep을 수행하면 속도를 줄일 수 있음_

#오른 쪽 마우스 클릭
pyautogui.click(button='right')

#(816,81) -> (539,80) 
pg.moveTo(816,81, 2) 
pg.dragTo(539,80, 2)

# 글자 입력; 한글은 동작 안함
pg.typewrite('**message**', interval=0.1)

#단축키 입력
pg.hotkey('ctrl', 'v')

[pandas]
#pandas 패키지 import
import pandas as pd

#엑셀 파일 읽기
df = pd.read_excel('./메시지.xlsx ')

# itterrows는 df로 부터 row들을 가져 옮
# 파일 read시 파일 경로만 파라메터로 넘길 경우 , 첫번째 열을 컬럼명 열로 사용함
for i, row in df.iterrows():
    print(i, row['이름'])           # ''이름' 컬럼 출력
    print(i, row['메시지'])  


# 전체 rows가 아닌 앞에서 부터 2개만 가져 오고 싶을 경우
for i, row in df.head(2).iterrows():
