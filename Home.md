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

* routes 폴더 내 Home.jsx, Subpage.jsx 파일 생성

```jsx
const Home = () => {
  return <>Home</>
};

export default Home;
```
* routes를 이용하기 위해 App.jsx를 다음과 같이 수정

```jsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import Home from "./routes/Home";
import Subpage from "./routes/Subpage";

const routes = createBrowserRouter([
  {
    path: "/",
    element: <Home />
  },
  {
    path: "/subpage",
    element: <Subpage />
  },
]);

function App() {
  return (
    <RouterProvider router={routes} />
  )
}

export default App

```
* <Link />를 이용하여 페이지 이동을 할 수 있음

```jsx
import { Link } from "react-router-dom";

const Home = () => {
    return (
        <>
            <main>
                <h1>React Simte</h1>
                <Link to={`/subpage`}>Go to subpage &rarr;</Link>
            </main>
        </>
    );
};

export default Home;
```

## Components & Props


