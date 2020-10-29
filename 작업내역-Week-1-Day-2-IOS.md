### 전체 내역
- 프로젝트 생성
- CocoaPod을 활용한 라이브러리 추가
- MainStoryBoard 화면 구성

### MainStoryBoard 화면 구성

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f50afbdc-fa79-4ab8-b242-3b77c126bccc/_2020-10-29__9.06.56.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f50afbdc-fa79-4ab8-b242-3b77c126bccc/_2020-10-29__9.06.56.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201029%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201029T123811Z&X-Amz-Expires=86400&X-Amz-Signature=4943350c1f4ec70dda926486c8bd02530f68bb9c079a322c6647c4f07b134721&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22_2020-10-29__9.06.56.png%22)

### SwiftLint 적용

사용 규칙

```yaml
disabled_rules:
- line_length
- trailing_whitespace

included:

excluded:
- Pods
- IssueTracker/SceneDelegate.swift
- IssueTracker/AppDelegate.swift
```

### CocoaPods 적용

PodFile

```ruby
# Uncomment the next line to define a global platform for your project
platform :ios, '10.0'

target 'IssueTracker' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for IssueTracker
  pod 'SwiftLint'
  pod 'Kingfisher'
  pod 'Alamofire'

end
```