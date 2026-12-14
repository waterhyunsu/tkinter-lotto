# Tkinter 번호 추첨기

버튼 클릭을 Python 함수에 연결하는 작은 GUI 실습입니다. [main.py](main.py)에서 1부터 45까지의 숫자 중 `random.sample`로 서로 다른 6개를 선택해 새 레이블에 표시합니다.

## 실행

Tkinter가 포함된 Python 3 환경에서 저장소 루트를 엽니다.

```bash
python -m tkinter
python main.py
```

첫 명령으로 테스트 창이 뜨면 닫고 다음 명령을 실행합니다. **번호확인**을 누를 때마다 새 결과가 추가됩니다. 한 줄 안에 중복이 없는지와 각 숫자가 1~45 범위인지 확인합니다.
