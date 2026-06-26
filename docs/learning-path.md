# Lộ trình học ReactJS chi tiết

## Mục tiêu

Tài liệu này giúp bạn học ReactJS theo hướng thực tế, từ nền tảng JavaScript đến khi có thể làm được một ứng dụng frontend kết nối với backend Spring Boot.

Sau khi học xong lộ trình này, bạn nên làm được:

- Tạo project React bằng Vite
- Viết component
- Sử dụng JSX
- Truyền dữ liệu bằng props
- Quản lý state bằng `useState`
- Xử lý event
- Render danh sách
- Làm form
- Gọi API
- Sử dụng React Router
- Làm CRUD với backend
- Làm login/logout bằng JWT
- Tổ chức project React rõ ràng
- Sử dụng UI library
- Biết hướng học tiếp Next.js

---

## 0. Kiến thức cần có trước khi học ReactJS

Trước khi học ReactJS, bạn nên nắm cơ bản các phần sau.

### 0.1. HTML cơ bản

Cần biết:

- Các thẻ HTML thông dụng
- `div`, `span`, `h1` đến `h6`
- `p`, `a`, `img`
- `ul`, `ol`, `li`
- `table`
- `form`, `input`, `button`, `select`, `textarea`
- Cách chia layout cơ bản

Ví dụ:

```html
<div>
  <h1>Product List</h1>
  <button>Add Product</button>
</div>
```

### 0.2. CSS cơ bản

Cần biết:

- Selector
- Class
- Id
- Box model
- Margin
- Padding
- Border
- Display
- Flexbox
- Grid cơ bản
- Responsive cơ bản

Ví dụ:

```css
.card {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

### 0.3. JavaScript ES6+

Đây là phần rất quan trọng vì React dùng JavaScript rất nhiều.

Cần học:

- `let`, `const`
- Function
- Arrow function
- Object
- Array
- Destructuring
- Spread/rest operator
- Template string
- `map`
- `filter`
- `find`
- `reduce`
- Import/export
- Promise
- `async/await`
- `fetch`

Ví dụ:

```js
const user = {
  name: "Tam",
  age: 25
};

const { name, age } = user;

const numbers = [1, 2, 3];

const doubled = numbers.map(item => item * 2);
```

Call API bằng JavaScript:

```js
async function getUsers() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");
  const data = await response.json();
  console.log(data);
}
```

---

## 1. Giai đoạn 1: Làm quen với ReactJS

### Mục tiêu

Hiểu ReactJS là gì, biết tạo project và viết component đầu tiên.

### Nội dung cần học

- ReactJS là gì
- SPA là gì
- Component là gì
- JSX là gì
- Cách tạo project bằng Vite
- Cấu trúc project React cơ bản

### Tạo project React bằng Vite

```bash
npm create vite@latest my-react-app
```

Chọn:

```txt
Framework: React
Variant: JavaScript hoặc TypeScript
```

Sau đó chạy:

```bash
cd my-react-app
npm install
npm run dev
```

### Cấu trúc project cơ bản

```txt
my-react-app
├── public
├── src
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

Ý nghĩa:

- `main.jsx`: file khởi động ứng dụng
- `App.jsx`: component chính
- `index.css`: file CSS global
- `package.json`: quản lý dependencies và scripts

### Component đầu tiên

```jsx
function App() {
  return (
    <div>
      <h1>Hello React</h1>
    </div>
  );
}

export default App;
```

---

## 2. Giai đoạn 2: Component, JSX, Props, State

Đây là phần cốt lõi nhất của ReactJS.

---

### 2.1. Component

Component là một khối giao diện có thể tái sử dụng.

Ví dụ:

```jsx
function UserCard() {
  return (
    <div>
      <h2>Nguyen Tam</h2>
      <p>Java Developer</p>
    </div>
  );
}

export default UserCard;
```

Dùng component:

```jsx
import UserCard from "./UserCard";

function App() {
  return (
    <div>
      <UserCard />
    </div>
  );
}
```

Cần nhớ:

- Component là function
- Component trả về JSX
- Tên component viết hoa chữ cái đầu
- Một component nên làm một nhiệm vụ rõ ràng

---

### 2.2. JSX

JSX giống HTML nhưng viết trong JavaScript.

Ví dụ:

```jsx
const name = "Tam";

function App() {
  return <h1>Hello {name}</h1>;
}
```

Một số quy tắc JSX:

- `class` trong HTML đổi thành `className`
- `for` trong HTML đổi thành `htmlFor`
- Biểu thức JavaScript viết trong `{}`
- Component chỉ return một parent element

Ví dụ đúng:

```jsx
function App() {
  return (
    <div>
      <h1>Title</h1>
      <p>Description</p>
    </div>
  );
}
```

Ví dụ dùng Fragment:

```jsx
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Description</p>
    </>
  );
}
```

---

### 2.3. Props

Props dùng để truyền dữ liệu từ component cha xuống component con.

Ví dụ:

```jsx
function UserCard({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

function App() {
  return (
    <div>
      <UserCard name="Tam" age={25} />
      <UserCard name="Nam" age={22} />
    </div>
  );
}
```

Cần nhớ:

- Props là dữ liệu đầu vào của component
- Props chỉ đọc
- Không sửa trực tiếp props trong component con
- Props giúp component tái sử dụng tốt hơn

---

### 2.4. State với useState

State là dữ liệu có thể thay đổi trong component.

Ví dụ:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Số hiện tại: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Tăng
      </button>
    </div>
  );
}

export default Counter;
```

Ý nghĩa:

- `count`: giá trị state hiện tại
- `setCount`: hàm cập nhật state
- `useState(0)`: giá trị khởi tạo là `0`

Ví dụ state object:

```jsx
import { useState } from "react";

function Profile() {
  const [user, setUser] = useState({
    name: "Tam",
    age: 25
  });

  function updateName() {
    setUser({
      ...user,
      name: "Nguyen Tam"
    });
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.age}</p>
      <button onClick={updateName}>Update Name</button>
    </div>
  );
}
```

---

## 3. Giai đoạn 3: Event, Conditional Rendering, List Rendering

### 3.1. Event handling

Bắt sự kiện click:

```jsx
function App() {
  function handleClick() {
    alert("Clicked");
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

Truyền tham số vào event:

```jsx
function App() {
  function handleDelete(id) {
    console.log("Delete user", id);
  }

  return (
    <button onClick={() => handleDelete(10)}>
      Delete
    </button>
  );
}
```

Các event thường dùng:

- `onClick`
- `onChange`
- `onSubmit`
- `onBlur`
- `onFocus`

---

### 3.2. Conditional rendering

Hiển thị giao diện theo điều kiện.

Ví dụ:

```jsx
function App() {
  const isLogin = true;

  return (
    <div>
      {isLogin ? <h1>Welcome</h1> : <h1>Please login</h1>}
    </div>
  );
}
```

Ví dụ với `&&`:

```jsx
function App() {
  const isLoading = true;

  return (
    <div>
      {isLoading && <p>Loading...</p>}
    </div>
  );
}
```

---

### 3.3. Render list

Render danh sách bằng `map`.

```jsx
function App() {
  const users = [
    { id: 1, name: "Tam" },
    { id: 2, name: "Nam" }
  ];

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Cần nhớ:

- Khi render list, luôn cần `key`
- `key` nên là `id`
- Không nên dùng index làm key nếu dữ liệu có thể thay đổi vị trí

---

## 4. Giai đoạn 4: Form trong React

Form là phần rất quan trọng vì ứng dụng thực tế có rất nhiều form.

### 4.1. Controlled input

```jsx
import { useState } from "react";

function LoginForm() {
  const [username, setUsername] = useState("");

  return (
    <div>
      <input
        value={username}
        onChange={(event) => setUsername(event.target.value)}
        placeholder="Username"
      />

      <p>Username: {username}</p>
    </div>
  );
}
```

### 4.2. Form nhiều field

```jsx
import { useState } from "react";

function LoginForm() {
  const [form, setForm] = useState({
    username: "",
    password: ""
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setForm({
      ...form,
      [name]: value
    });
  }

  function handleSubmit(event) {
    event.preventDefault();
    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        value={form.username}
        onChange={handleChange}
        placeholder="Username"
      />

      <input
        name="password"
        type="password"
        value={form.password}
        onChange={handleChange}
        placeholder="Password"
      />

      <button type="submit">Login</button>
    </form>
  );
}

export default LoginForm;
```

### 4.3. Kiến thức cần nắm về form

- `value`
- `onChange`
- `event.target.value`
- `event.target.name`
- `event.preventDefault()`
- Submit form
- Validate required
- Hiển thị lỗi
- Disable button khi loading

---

## 5. Giai đoạn 5: useEffect và call API

### 5.1. useEffect là gì?

`useEffect` dùng để xử lý side effect.

Ví dụ side effect:

- Call API
- Lắng nghe event
- Set document title
- Timer
- Đồng bộ dữ liệu với bên ngoài component

Ví dụ:

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component mounted");
  }, []);

  return <h1>Hello React</h1>;
}
```

Ý nghĩa dependency array:

```jsx
useEffect(() => {
  // Chạy sau mỗi lần render
});
```

```jsx
useEffect(() => {
  // Chạy một lần khi component mount
}, []);
```

```jsx
useEffect(() => {
  // Chạy khi productId thay đổi
}, [productId]);
```

---

### 5.2. Call API bằng fetch

```jsx
import { useEffect, useState } from "react";

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  async function fetchUsers() {
    try {
      setLoading(true);

      const response = await fetch("https://jsonplaceholder.typicode.com/users");

      if (!response.ok) {
        throw new Error("Failed to fetch users");
      }

      const data = await response.json();
      setUsers(data);
    } catch (error) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  }

  useEffect(() => {
    fetchUsers();
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Error: {error}</p>;
  }

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default UserList;
```

Cần học kỹ:

- Loading state
- Error state
- Empty state
- Call API khi component mount
- Call API khi dependency thay đổi

---

## 6. Giai đoạn 6: React Router

React Router giúp tạo ứng dụng nhiều trang ở phía frontend.

### 6.1. Cài đặt

```bash
npm install react-router-dom
```

### 6.2. Cấu hình route cơ bản

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function HomePage() {
  return <h1>Home</h1>;
}

function ProductPage() {
  return <h1>Product</h1>;
}

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/products">Products</Link>
      </nav>

      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/products" element={<ProductPage />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### 6.3. Dynamic route

```jsx
import { useParams } from "react-router-dom";

function ProductDetailPage() {
  const { id } = useParams();

  return <h1>Product ID: {id}</h1>;
}
```

Route:

```jsx
<Route path="/products/:id" element={<ProductDetailPage />} />
```

### 6.4. Điều hướng bằng useNavigate

```jsx
import { useNavigate } from "react-router-dom";

function LoginPage() {
  const navigate = useNavigate();

  function handleLogin() {
    navigate("/dashboard");
  }

  return <button onClick={handleLogin}>Login</button>;
}
```

Cần học:

- `BrowserRouter`
- `Routes`
- `Route`
- `Link`
- `NavLink`
- `useNavigate`
- `useParams`
- Nested routes
- Protected route

---

## 7. Giai đoạn 7: Tổ chức project React

Không nên viết tất cả code trong `App.jsx`.

Cấu trúc gợi ý:

```txt
src
├── api
│   ├── axiosClient.js
│   └── productApi.js
├── assets
├── components
│   ├── Header.jsx
│   └── Sidebar.jsx
├── constants
├── hooks
├── layouts
│   └── MainLayout.jsx
├── pages
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
│   ├── ProductListPage.jsx
│   └── ProductDetailPage.jsx
├── routes
│   └── AppRoutes.jsx
├── stores
├── utils
├── App.jsx
└── main.jsx
```

### 7.1. Tách API service

```js
// src/api/productApi.js

const BASE_URL = "http://localhost:8080/api";

export async function getProducts() {
  const response = await fetch(`${BASE_URL}/products`);

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

Dùng trong page:

```jsx
import { useEffect, useState } from "react";
import { getProducts } from "../api/productApi";

function ProductListPage() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    getProducts().then(setProducts);
  }, []);

  return (
    <div>
      {products.map(product => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}

export default ProductListPage;
```

---

## 8. Giai đoạn 8: Kết nối React với Spring Boot

Vì bạn có nền Java/Spring Boot, nên nên luyện React theo hướng frontend gọi API backend.

### 8.1. Backend Spring Boot trả JSON

Ví dụ:

```java
@GetMapping("/api/products")
public List<ProductResponse> getProducts() {
    return productService.getProducts();
}
```

React gọi API:

```js
fetch("http://localhost:8080/api/products")
```

### 8.2. CORS

Frontend thường chạy ở:

```txt
http://localhost:5173
```

Backend thường chạy ở:

```txt
http://localhost:8080
```

Nếu gặp lỗi CORS, có thể cấu hình trong Spring Boot:

```java
@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                        .allowedOrigins("http://localhost:5173")
                        .allowedMethods("*")
                        .allowedHeaders("*");
            }
        };
    }
}
```

---

## 9. Giai đoạn 9: Axios

Sau khi biết `fetch`, nên học thêm `axios`.

### 9.1. Cài đặt

```bash
npm install axios
```

### 9.2. Tạo axios client

```js
// src/api/axiosClient.js

import axios from "axios";

const axiosClient = axios.create({
  baseURL: "http://localhost:8080/api",
  headers: {
    "Content-Type": "application/json"
  }
});

export default axiosClient;
```

### 9.3. Tạo API module

```js
// src/api/productApi.js

import axiosClient from "./axiosClient";

export function getProducts() {
  return axiosClient.get("/products").then(res => res.data);
}

export function getProductById(id) {
  return axiosClient.get(`/products/${id}`).then(res => res.data);
}

export function createProduct(data) {
  return axiosClient.post("/products", data).then(res => res.data);
}

export function updateProduct(id, data) {
  return axiosClient.put(`/products/${id}`, data).then(res => res.data);
}

export function deleteProduct(id) {
  return axiosClient.delete(`/products/${id}`).then(res => res.data);
}
```

---

## 10. Giai đoạn 10: CRUD trong React

Nên luyện CRUD với một module cụ thể, ví dụ Product.

### Chức năng cần làm

- Danh sách sản phẩm
- Xem chi tiết sản phẩm
- Thêm sản phẩm
- Sửa sản phẩm
- Xóa sản phẩm
- Search sản phẩm
- Pagination cơ bản
- Loading
- Error
- Confirm trước khi xóa

### Flow CRUD

```txt
ProductListPage
  -> gọi API getProducts
  -> render table/list
  -> click Create
  -> ProductCreatePage
  -> submit form
  -> gọi API createProduct
  -> quay lại ProductListPage
```

---

## 11. Giai đoạn 11: Authentication

Sau khi biết CRUD, hãy học login/logout.

### 11.1. Kiến thức cần học

- Login form
- Gửi username/password tới backend
- Backend trả access token
- Lưu token
- Gắn token vào request header
- Protected route
- Logout
- Xử lý lỗi 401 Unauthorized
- Refresh token

### 11.2. Lưu token

```js
localStorage.setItem("accessToken", token);
```

Lấy token:

```js
const token = localStorage.getItem("accessToken");
```

Xóa token khi logout:

```js
localStorage.removeItem("accessToken");
```

### 11.3. Gắn token vào request

```js
const token = localStorage.getItem("accessToken");

fetch("http://localhost:8080/api/profile", {
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

Với axios interceptor:

```js
axiosClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("accessToken");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

### 11.4. Protected route

Ví dụ đơn giản:

```jsx
import { Navigate } from "react-router-dom";

function ProtectedRoute({ children }) {
  const token = localStorage.getItem("accessToken");

  if (!token) {
    return <Navigate to="/login" />;
  }

  return children;
}

export default ProtectedRoute;
```

Dùng:

```jsx
<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <DashboardPage />
    </ProtectedRoute>
  }
/>
```

---

## 12. Giai đoạn 12: UI Library

Sau khi React cơ bản ổn, nên học một UI library để làm giao diện nhanh hơn.

### Nên chọn một trong ba hướng

- MUI: hợp dashboard, admin, hệ thống quản trị
- Ant Design: hợp ứng dụng nội bộ doanh nghiệp
- Tailwind CSS: linh hoạt, phổ biến, dễ customize giao diện

Với người học backend Java/Spring Boot muốn làm admin/dashboard, có thể chọn:

```txt
React + MUI
```

hoặc:

```txt
React + Ant Design
```

### Ví dụ MUI

Cài đặt:

```bash
npm install @mui/material @emotion/react @emotion/styled
```

Dùng Button:

```jsx
import Button from "@mui/material/Button";

function App() {
  return <Button variant="contained">Save</Button>;
}
```

---

## 13. Giai đoạn 13: Form nâng cao và validation

Form thực tế thường phức tạp, nên học thêm React Hook Form và Zod.

### 13.1. Cài đặt

```bash
npm install react-hook-form zod @hookform/resolvers
```

### 13.2. React Hook Form cơ bản

```jsx
import { useForm } from "react-hook-form";

function LoginPage() {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm();

  function onSubmit(data) {
    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("username", { required: "Username is required" })}
      />

      {errors.username && <p>{errors.username.message}</p>}

      <button type="submit">Login</button>
    </form>
  );
}

export default LoginPage;
```

### 13.3. Nội dung cần học

- Required validation
- Validate email
- Validate password
- Validate min/max length
- Hiển thị lỗi
- Disable submit button
- Loading khi submit
- Reset form
- Default values
- Form create/update dùng chung

---

## 14. Giai đoạn 14: State management

Ban đầu chỉ cần `useState`.

Sau đó học theo thứ tự:

```txt
useState
-> props drilling
-> useContext
-> Zustand
-> Redux Toolkit nếu dự án yêu cầu
```

### 14.1. Context API

Dùng cho dữ liệu global đơn giản, ví dụ user đang login.

```jsx
import { createContext, useContext, useState } from "react";

const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```

### 14.2. Zustand

Zustand dễ học hơn Redux và phù hợp với nhiều project vừa và nhỏ.

Cài đặt:

```bash
npm install zustand
```

Ví dụ:

```js
import { create } from "zustand";

export const useAuthStore = create((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  logout: () => set({ user: null })
}));
```

Dùng:

```jsx
import { useAuthStore } from "./stores/authStore";

function Profile() {
  const user = useAuthStore(state => state.user);

  return <h1>{user?.name}</h1>;
}
```

---

## 15. Giai đoạn 15: Data fetching chuyên nghiệp với TanStack Query

Sau khi biết `useEffect + axios`, nên học thêm TanStack Query.

### 15.1. TanStack Query giải quyết vấn đề gì?

- Fetch data
- Cache data
- Loading state
- Error state
- Refetch
- Pagination
- Mutation create/update/delete
- Đồng bộ dữ liệu sau khi mutation

### 15.2. Cài đặt

```bash
npm install @tanstack/react-query
```

### 15.3. Ví dụ useQuery

```jsx
import { useQuery } from "@tanstack/react-query";
import { getProducts } from "../api/productApi";

function ProductListPage() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["products"],
    queryFn: getProducts
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;

  return (
    <div>
      {data.map(product => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}

export default ProductListPage;
```

---

## 16. Giai đoạn 16: TypeScript với React

Sau khi làm được React bằng JavaScript, nên học TypeScript.

### 16.1. Cần học

- `type`
- `interface`
- Typing props
- Typing state
- Typing API response
- Typing event
- Generic cơ bản

### 16.2. Typing props

```tsx
type UserCardProps = {
  name: string;
  age: number;
};

function UserCard({ name, age }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}

export default UserCard;
```

### 16.3. Typing API response

```tsx
type Product = {
  id: number;
  name: string;
  price: number;
};

const [products, setProducts] = useState<Product[]>([]);
```

---

## 17. Giai đoạn 17: Testing cơ bản

Không cần học quá sớm, nhưng nếu muốn làm chuyên nghiệp thì nên biết.

### Công cụ

- Vitest
- React Testing Library

### Cài đặt

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

### Nội dung cần học

- Test component render đúng không
- Test click button
- Test nhập form
- Test submit form
- Mock API cơ bản

---

## 18. Giai đoạn 18: Build và deploy

### 18.1. Build project

```bash
npm run build
```

Sau khi build, Vite tạo thư mục:

```txt
dist
```

### 18.2. Preview sau khi build

```bash
npm run preview
```

### 18.3. Dockerfile đơn giản

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
```

---

# Lộ trình học theo tuần

## Tuần 1: JavaScript ES6+ và React cơ bản

### Học

- ES6+
- JSX
- Component
- Props
- State
- Event

### Bài tập

- Counter app
- User card list
- Toggle show/hide
- Todo list đơn giản

---

## Tuần 2: Form, list, useEffect

### Học

- Render list
- Conditional rendering
- Form
- `useEffect`
- Call API

### Bài tập

- Todo app có thêm/sửa/xóa
- Search user
- Product list call API giả

---

## Tuần 3: Router và project structure

### Học

- React Router
- Layout
- Page
- Component reuse
- Tách API service

### Bài tập

- Trang Home
- Trang Product List
- Trang Product Detail
- Trang Cart đơn giản

---

## Tuần 4: Kết nối Spring Boot

### Học

- REST API
- Axios
- CORS
- CRUD
- Loading/error state

### Bài tập

Làm project:

```txt
React frontend + Spring Boot backend
```

Chức năng:

- Product CRUD
- Category CRUD
- Search product
- Pagination đơn giản

---

## Tuần 5: Login và authentication

### Học

- Login
- JWT
- localStorage
- axios interceptor
- Protected route
- Logout

### Bài tập

- Login page
- Register page
- Profile page
- Chặn route nếu chưa login
- Xử lý 401 Unauthorized

---

## Tuần 6: UI library và form validation

### Học

- MUI hoặc Ant Design
- React Hook Form
- Zod hoặc Yup

### Bài tập

- Admin dashboard
- Product management
- User management
- Form validate đầy đủ

---

## Tuần 7: State management và TanStack Query

### Học

- Context API
- Zustand
- TanStack Query

### Bài tập

- Auth store
- Cart store
- Cache product list
- Create/update/delete product bằng mutation

---

## Tuần 8: TypeScript và hoàn thiện project

### Học

- React TypeScript
- Type props
- Type API response
- Build
- Deploy

### Bài tập cuối

Xây dựng một app hoàn chỉnh:

- Login/logout
- Dashboard
- Product CRUD
- Category CRUD
- Upload ảnh
- Search/filter/pagination
- Role admin/user
- Kết nối Spring Boot API

---

# Project nên làm để luyện ReactJS

## Project 1: Todo App

### Chức năng

- Thêm task
- Xóa task
- Sửa task
- Đánh dấu hoàn thành
- Filter all/done/undone

### Kỹ năng học được

- `useState`
- Props
- List rendering
- Event
- Form

---

## Project 2: Product Management

### Chức năng

- Danh sách sản phẩm
- Thêm sản phẩm
- Sửa sản phẩm
- Xóa sản phẩm
- Xem chi tiết
- Search

### Kỹ năng học được

- React Router
- Form
- Call API
- Axios
- CRUD

---

## Project 3: Admin Dashboard

### Chức năng

- Login
- Dashboard
- Quản lý user
- Quản lý product
- Quản lý category
- Protected route

### Kỹ năng học được

- Authentication
- Layout
- Role
- State management
- UI library

---

## Project 4: Ecommerce mini

### Chức năng

- Trang chủ
- Danh sách sản phẩm
- Chi tiết sản phẩm
- Giỏ hàng
- Checkout giả lập
- Login/logout

### Kỹ năng học được

- Routing
- Global state
- API
- Cart logic
- UI

---

# Thứ tự học thư viện nên theo

Không nên học quá nhiều thư viện ngay từ đầu.

Thứ tự nên là:

```txt
1. React core
2. React Router
3. Axios
4. MUI hoặc Tailwind CSS
5. React Hook Form
6. Zod hoặc Yup
7. Zustand
8. TanStack Query
9. TypeScript
10. Vitest
```

---

# Sai lầm thường gặp khi học ReactJS

## 1. Học Next.js quá sớm

Nếu chưa hiểu React mà học Next.js, bạn sẽ dễ rối ở:

- Server Component
- Client Component
- `use client`
- SSR
- Routing
- Data fetching

Nên học React cơ bản trước, sau đó mới học Next.js.

## 2. Học Redux quá sớm

Mới học React chưa cần Redux ngay.

Nên học theo thứ tự:

```txt
useState -> Context API -> Zustand -> Redux Toolkit
```

## 3. Không luyện form

Dự án thực tế có rất nhiều form, nên cần luyện kỹ:

- Login form
- Register form
- Search form
- Create form
- Update form
- Validate form

## 4. Không biết tách component

Nếu viết tất cả trong `App.jsx`, project sẽ rất khó bảo trì.

Nên tập tách:

- Page
- Layout
- Component
- API service
- Hook
- Store
- Utils

## 5. Không hiểu useEffect

`useEffect` là phần nhiều người học sai.

Cần hiểu kỹ:

- Khi nào effect chạy
- Dependency array
- Cleanup
- Call API
- Tránh infinite loop

---

# Checklist trước khi học Next.js

Khi làm được các phần dưới đây, bạn có thể bắt đầu học Next.js:

- Tạo project React bằng Vite
- Viết component
- Truyền props
- Dùng `useState`
- Dùng `useEffect`
- Render list bằng `map`
- Làm form
- Validate form cơ bản
- Call API
- Dùng React Router
- Làm CRUD
- Làm login/logout JWT
- Tách project structure
- Dùng UI library cơ bản
- Hiểu client-side rendering

---

# Lộ trình ngắn gọn nhất

Nếu muốn học nhanh để làm được việc, hãy đi theo thứ tự:

```txt
JavaScript ES6+
-> React component
-> JSX
-> Props/state
-> Event/form/list
-> useEffect/call API
-> React Router
-> Axios
-> CRUD với Spring Boot
-> Login JWT
-> UI library
-> React Hook Form
-> Zustand
-> TanStack Query
-> TypeScript
-> Next.js
```

---

# Gợi ý project cuối khóa

## Product Management System

Đây là project phù hợp nếu bạn có nền backend Java/Spring Boot.

### Công nghệ

Frontend:

- ReactJS
- Vite
- React Router
- Axios
- MUI hoặc Ant Design
- React Hook Form
- Zod
- Zustand
- TanStack Query

Backend:

- Spring Boot
- Spring Security
- JWT
- MySQL
- JPA/Hibernate

### Chức năng

- Login
- Logout
- Dashboard
- Product list
- Product detail
- Create product
- Update product
- Delete product
- Category management
- User profile
- Search
- Filter
- Pagination
- Upload ảnh
- Role admin/user

### Màn hình đề xuất

```txt
/login
/dashboard
/products
/products/create
/products/:id
/products/:id/edit
/categories
/profile
```

---

# Kết luận

Bạn nên học ReactJS theo hướng:

```txt
Học lý thuyết ngắn
-> Code ví dụ nhỏ
-> Làm bài tập
-> Làm project
-> Kết nối backend thật
```

Không nên chỉ xem video mà không code. Với mỗi phần học, hãy tạo một project nhỏ để thực hành ngay.

Sau khi hoàn thành lộ trình này, bạn có thể học tiếp:

- Next.js
- TypeScript nâng cao
- Testing nâng cao
- Performance optimization
- Design system
- Frontend architecture
