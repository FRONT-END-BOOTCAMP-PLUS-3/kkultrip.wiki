
<br>
<br>
❤️ 꿀트립 프로젝트에 오신 것을 환영합니다 🤗
<br>
<br>
# 👪 꿀트립 프로젝트의 구성원

| [김종윤(T)](https://github.com/whddbsl)                                                                  | [김재연](https://github.com/getsoss)                                                                | [박소정](https://github.com/sojeong32)                                                                | [심동섭](https://github.com/ShimDongseup)                                                                  |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| ![김종윤의 프로필 사진](https://github.com/user-attachments/assets/efd1f3b5-4112-4f7d-bc81-783a3bef1940) | ![김재연 프로필 사진](https://github.com/user-attachments/assets/7fd7aca2-edb7-44af-b783-138d9a447236) | ![박소정의 프로필 사진](https://github.com/user-attachments/assets/25adaf75-9eec-43a3-a167-6696b1bd45ca) | ![심동섭의 프로필 사진](https://github.com/user-attachments/assets/ee5640bb-20e3-48c9-af77-f93b4161b7ed) |

<br>

# 👊 프로젝트 목표

> ❗ <strong>팀목표: 완성도있는 서비스를 완성하여 사용자들이 약속을 잡고 관리할때 우리가 만든 서비스를 실제로 사용하게끔 하는것이고 프로젝트 기간동안 다툼없이 잘 마무리 하는 것입니다.</strong>


<br>

# 💬 컨벤션

### 📌 커밋 컨벤션
<ul>
<li><code>feat</code> : 새로운 기능 추가</li>
<li><code>fix</code> : 버그 수정</li>
<li><code>refactor</code> : 코드 리팩토링</li>
<li><code>style</code> : 컴포넌트 생성 및 스타일 변경</li>
<li><code>chore</code> : 화면 및 로직의 변화가 없는 작업(ex: 주석 삭제)</li>
<li><code>setting</code> : Eslint, dependency, config 파일 등의 수정 사항 </li>
<li><code>docs</code> : README 파일 수정</li>
<li><code>file</code> : file 파일 수정</li>
<li><code>hooks</code> : hooks 생성 및 수정</li>
</ul>
<br>


## 네이밍 컨벤션

- **직관적인 네이밍**
  - 의미를 직관적으로 파악할 수 있도록 가급적 약어를 사용하지 않습니다.

  ```jsx
  // bad
  const cArchitecture;

  // good
  const cleanArchitecture;
  ```
- **변수명**
   - 카멜 케이스를 사용합니다.
```jsx
const menuPrice = 1000;

```


- **폴더명**
  - 소문자를 사용합니다.

- **파일명**
  - 파일명은 함수명과 동일하게 파스칼 케이스를 사용합니다.

- **컴포넌트**
  - 공용 컴포넌트는 components 폴더에 저장합니다.
  - 특정 페이지 전용 컴포넌트는 해당 페이지 폴더에 저장합니다.
  - 특정 페이지 전용 컴포넌트는 상위에 **_comopnents** 폴더 하위에 생성합니다.
  - components/Button.tsx (공용)
  - myPage/_components/MyPageComponent.tsx (특정)

- **상수**
  - 상수는 스네이크 케이스를 활용해 대문자와 _로 선언합니다.
```jsx
const THIS_IS_CONSTANT = 'string';
```

- **함수**
  - const와 화살표 함수를 사용합니다.
```jsx
const Home = () => {
  return <div>Home Page</div>;
};

export default Home;
```


- **Props 핸들러 함수**
  - props로 전달되는 핸들러 함수는 on 접두사를 사용합니다.

```tsx
interface Props {
  onClick: (event) => void;
}

const Component = ({ onClick }: Props) => {
  return <button onClick={onClick}>Click</button>;
};

```

- **컴포넌트 내부 핸들러 함수**
  - 컴포넌트 내부에서 정의하는 이벤트 핸들러 함수는 handle 접두사를 사용합니다.
```tsx
const Component = () => {
  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    console.log(event);
  };

  return <button onClick={handleClick}>Click</button>;
};
```

- **Children Props**
  - children을 포함하는 경우 React.ReactNode로 타입을 지정합니다.

```tsx
type Props = {
  children: React.ReactNode;
};

const Component = ({ children }: Props) => {
  return <div>{children}</div>;
};
```

- **any 사용 제한**
  - 타입이 매우 복잡한 경우를 제외하고 any 타입을 사용하지 않습니다.
  - unknown 사용 시 조건문 사용

- **CSS 네이밍**
  - container > wraper > box 
  - 카멜케이스


# 📆 데일리 스크럼
MoongChiJa 프로젝트는 2025년 1월 16일 ~ 2025년 2월 13일까지의 기간 동안 진행되었습니다.

#### 📅 프로젝트 (01월 16일 ~ 02월 12일)

| 일       | 월  | 화  | 수         | 목  | 금  | 토  |
|----------|-----|-----|------------|-----|-----|-----|
|          |     |     | 1      | 2   | 3   | 4   |
| 5        | 6   | 7   | 8          | 9   | 10  | 11  |
| 12       | 13  | 14  | 15         | [16](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250116(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [17](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250117(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | 18  |
| 19       | [20](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250120(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [21](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250121(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [22](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250122(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)         | [23](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250123(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [24](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250124(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | 25  |
| 26       | [27](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250127(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [28](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250128(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [29](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250129(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    | [30](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250130(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [31](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250131(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  |     |


| 일  | 월  | 화  | 수  | 목  | 금  | 토        |
|-----|-----|-----|-----|-----|-----|-----------|
|          |      |      |      |      |      | 1    |
| 2        |  [3](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250203(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    |  [4](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250204(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    |  [5](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250205(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    |  [6](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250206(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    | [7](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250207(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)    | 8         |
| 9        | [10](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250210(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)   | [11](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250211(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)   | [12](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250212(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)   | 13   | 14   | 15        |
| 16       | 17   | 18   | 19   | 20   | 21   | 22        |
| 23       | 24   | 25   | 26   | 27   | 28   | 29        |



