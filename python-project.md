[pyautogui]
# 패키지 임포트
import pyautogui as pg 

# 현재 마우스 위치 가져 오기
x, y = pg.position() 

#100, 125 위치로 마우스 이동하기
pg.moveto(100, 125)

#마우스 클릭
pg.click()

 # 3번 클릭할건데 1초마다
pyautogui.click(clicks=3, interval=1)

#오른 쪽 마우스 클릭
pyautogui.click(button='right')

# 816,81 -> 539,80 
pg.moveTo(816,81, 2) 
pg.dragTo(539,80, 2)

# 글자 입력, 한글은 동작 안함
pg.typewrite('message', interval=0.1)

#단축키 입력
pg.hotkey('ctrl', 'v')

#키입력과 키입력 명령을 연속으로 실행 할 경우 너무 빠르게 입력이 되어 실제로 동작하여 입력이 안되는 문제가 있음. 이럴 때는 명령 사이에 sleep을 수행하면

[pyautogui]
# 패키지 임포트
import pyautogui as pg 

# 현재 마우스 위치 가져 오기
x, y = pg.position() 

#100, 125 위치로 마우스 이동하기
pg.moveto(100, 125)

#마우스 클릭
pg.click()

 # 3번 클릭할건데 1초마다
pyautogui.click(clicks=3, interval=1)

#오른 쪽 마우스 클릭
pyautogui.click(button='right')

# 816,81 -> 539,80 
pg.moveTo(816,81, 2) 
pg.dragTo(539,80, 2)

# 글자 입력, 한글은 동작 안함
pg.typewrite('message', interval=0.1)

#단축키 입력
pg.hotkey('ctrl', 'v')
