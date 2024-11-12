## setting
* vite로 설치

```
npm create vite@latest react-simte -- --template react
```
* sass 설치

```
npm i sass
```

* react-router-dom 설치

```
npm i react-router-dom
```

## 파일구조

***
* 다음과 같이 scss, routes, components 파일 생성 및 기존의 index.css, App.css는 .scss로 변경 후 scss 폴더로 이동

```
\(root)
└ src 📂
  └ assets 📂
  └ components 📂
  └ routes 📂
  └ scss 📂
```

## Routes
***
* routes 폴더 내 Home.jsx, Subpage.jsx 파일 생성

```jsx
const Home = () => {
  return <>Home</>
};

export default Home;
```

