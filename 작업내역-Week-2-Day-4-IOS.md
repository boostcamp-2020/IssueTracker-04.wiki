
## iOS

- 레이블뱃지 배경 색상에 따른 텍스트 색상 자동 설정

~~~swift
var visibleTextColor: UIColor {
        let ciColor = CIColor(color: self)
        let red = ciColor.red
        let green = ciColor.green
        let blue = ciColor.blue
        
        let yiq = ((red * 299) + (green * 587) + (blue * 114))/1000
        
        return yiq >= 128/255 ? UIColor.black : UIColor.white
    }
~~~

![](https://i.imgur.com/KkosIPO.png)

- panGesture를 활용한 ViewSlide UP/Down Effect
    - SlideView에서 Gesture y좌표 transition만큼 SlideView의 위치 변경
    - 최대 최소값을 설정하여 Gesture를 통한 이동 제한
    - Gesture가 끝났을때 SlideView의 위치를 판단하여 Slide UP/Down
    - Gesture velocity를 판별하여 일정 속도 이상이면 Gesture 방향에 따른 Slide UP/Down
    - ![](https://i.imgur.com/9yFrE4r.gif)
- 이슈 추가/수정 뷰 추가
- 이슈 추가/수정 뷰의 Textview의 context menu 추가
  ![](https://i.imgur.com/ldhh8x6.png)
- 이슈 상세 뷰의 라벨 넓이를 동적으로 계산하는 함수 구현
  ```swift
  func estimatedLabelHeight(height: CGFloat, fontSize: CGFloat) -> CGFloat {
    let maxSize = CGSize(width: CGFloat.greatestFiniteMagnitude, height: height)
    let estimatedSize = self.boundingRect(with: maxSize, options: [.usesLineFragmentOrigin], attributes: [.font: UIFont.systemFont(ofSize: fontSize)], context: nil)
    return estimatedSize.width
  }
  ```
  ![](https://i.imgur.com/kJrU1b5.png)
