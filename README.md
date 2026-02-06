# Full‑Stack Interview Preparation



*For 10+ Years Experienced Engineers (React · JavaScript · Node.js · Express)*



---



# 1️⃣ JavaScript (Core + Advanced)



## 🗣️ Oral / Conceptual Questions



### 1. What is the difference between `var`, `let`, and `const`?



**Answer:**



* `var`: function‑scoped, hoisted with `undefined`, allows re‑declaration.

* `let`: block‑scoped, hoisted but in TDZ, allows reassignment.

* `const`: block‑scoped, must be initialized, no reassignment (but objects can mutate).



---



### 2. Explain closures.



**Answer:**

A closure is created when a function remembers variables from its lexical scope even after the outer function has executed.

Used in data hiding, currying, callbacks.



---



### 3. Explain event loop in JavaScript.



**Answer:**

The event loop continuously checks the call stack and moves tasks from:



* microtask queue (Promises, `queueMicrotask`)

* macrotask queue (setTimeout, setInterval)

into the call stack when it is empty.

Microtasks always execute before macrotasks.



---



### 4. Difference between `==` and `===`?



**Answer:**



* `==` performs type coercion

* `===` checks both type and value (preferred)



---



### 5. What is debouncing and throttling?



**Answer:**



* **Debounce:** delays execution until a pause occurs (search input)

* **Throttle:** limits execution to once per interval (scroll events)



---



## 💻 Coding Questions



### 1. Implement debounce



```js

function debounce(fn, delay) {

let timer;

return function (...args) {

clearTimeout(timer);

timer = setTimeout(() => fn.apply(this, args), delay);

};

}

```



---



### 2. Flatten an array



```js

function flatten(arr) {

return arr.reduce(

(acc, val) => acc.concat(Array.isArray(val) ? flatten(val) : val),

[]

);

}

```



---



### 3. Polyfill for `Array.prototype.map`



```js

Array.prototype.myMap = function (cb) {

const result = [];

for (let i = 0; i < this.length; i++) {

result.push(cb(this[i], i, this));

}

return result;

};

```



---



# 2️⃣ React



## 🗣️ Oral / Conceptual Questions



### 1. How does React reconciliation work?



**Answer:**

React uses a virtual DOM and a diffing algorithm (O(n)) to compare previous and next trees, updating only the changed nodes.



---



### 2. Difference between controlled and uncontrolled components?



**Answer:**



* Controlled: state managed by React (`value`, `onChange`)

* Uncontrolled: DOM manages state via refs



---



### 3. Explain `useEffect` lifecycle.



**Answer:**



* Runs after render

* Dependency array controls execution

* Cleanup runs before next effect or unmount



---



### 4. How do you prevent unnecessary re‑renders?



**Answer:**



* `React.memo`

* `useCallback`

* `useMemo`

* Proper key usage



---



### 5. What problems does hooks solve?



**Answer:**



* Removes class components

* Avoids HOCs / render props nesting

* Enables reusable stateful logic



---



## 💻 Coding Questions



### 1. Implement a custom hook



```js

function usePrevious(value) {

const ref = React.useRef();

React.useEffect(() => {

ref.current = value;

}, [value]);

return ref.current;

}

```



---



### 2. Optimized list rendering



```jsx

const List = React.memo(({ items }) => (

<ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>

));

```



---



### 3. Controlled form example



```jsx

const [value, setValue] = useState('');

<input value={value} onChange​={e => setValue(e.target.value)} />

```



---



# 3️⃣ Node.js



## 🗣️ Oral / Conceptual Questions



### 1. How is Node.js non‑blocking?



**Answer:**

Node uses an event‑driven, single‑threaded model with async I/O handled by libuv.



---



### 2. What is the difference between `process.nextTick` and `setImmediate`?



**Answer:**



* `nextTick`: executes before promises

* `setImmediate`: executes in check phase



---



### 3. How do you handle errors in async Node code?



**Answer:**



* try/catch with async/await

* error‑handling middleware in Express



---



## 💻 Coding Questions



### 1. Read a file asynchronously



```js

const fs = require('fs/promises');

const data = await fs.readFile('file.txt', 'utf8');

```



---



### 2. Cluster example



```js

const cluster = require('cluster');

if (cluster.isMaster) cluster.fork();

```



---



# 4️⃣ Express.js



## 🗣️ Oral / Conceptual Questions



### 1. What is middleware in Express?



**Answer:**

Functions that have access to `req`, `res`, `next` and execute sequentially.



---



### 2. Difference between app‑level and router‑level middleware?



**Answer:**



* App‑level: applies globally

* Router‑level: applies to specific routes



---



### 3. How does error handling work in Express?



**Answer:**

Error middleware has 4 params `(err, req, res, next)`.



---



## 💻 Coding Questions



### 1. Basic CRUD route



```js

app.post('/api/items', (req, res) => {

res.status(201).json(req.body);

});

```



---


### 2. Custom middleware







```js



const logger = (req, res, next) => {



console.log(req.method, req.url);



next();



};



```







---







# 5️⃣ System Design (Expected for 10+ yrs)







## 🗣️ Oral Questions







### 1. How would you design a scalable Todo app?







**Answer:**







* Frontend: React



* Backend: Node + Express



* DB: PostgreSQL / MongoDB



* Caching: Redis



* Auth: JWT



* Deployment: Docker + Kubernetes







---







### 2. How do you handle high traffic APIs?







**Answer:**







* Load balancing



* Horizontal scaling



* Caching



* Rate limiting







---







# 6️⃣ Behavioral (Senior Level)







### 1. How do you handle production bugs?







**Answer:**







* Reproduce



* Rollback if needed



* Root cause analysis



* Add monitoring & tests







---







### 2. How do you mentor junior developers?







**Answer:**







* Code reviews



* Pair programming



* Documentation



* Encouraging ownership







---







## ✅ Final Tip







You are expected to:







* Explain **why**, not just **how**



* Write **clean, readable code**



* Talk about **trade‑offs**







---







*You can keep extending this document with real interview experiences.*







---







# 7️⃣ Advanced JavaScript Internals (Senior / Staff Level)







## 🗣️ Oral Questions







### 1. Explain JavaScript memory management and garbage collection.







**Answer:**



JavaScript uses automatic garbage collection. The most common strategy is **mark-and-sweep**, where reachable objects are marked starting from roots (global, stack), and unmarked objects are reclaimed. Memory leaks usually occur due to lingering references (closures, event listeners, caches).







---







### 2. What are hidden classes and inline caching?







**Answer:**



Modern JS engines (V8) optimize objects by creating hidden classes. Inline caching speeds up property access by remembering object shapes. Frequent shape changes (adding/removing props dynamically) degrade performance.







---







### 3. Explain prototype chain lookup cost.







**Answer:**



Property lookup traverses the prototype chain until found or null. Deep chains increase lookup time; prefer flat object structures in hot paths.







---







## 💻 Coding Questions







### 1. Implement throttle







```js



function throttle(fn, limit) {



let inThrottle = false;



return function (...args) {



if (!inThrottle) {



fn.apply(this, args);



inThrottle = true;



setTimeout(() => (inThrottle = false), limit);



}



};



}



```







---







### 2. Deep clone an object







```js



function deepClone(obj) {



if (obj === null || typeof obj !== 'object') return obj;



if (Array.isArray(obj)) return obj.map(deepClone);



const result = {};



for (const key in obj) result[key] = deepClone(obj[key]);



return result;



}



```







---







# 8️⃣ Advanced React (Senior Expectations)







## 🗣️ Oral Questions







### 1. Explain React Fiber in detail.







**Answer:**



Fiber is React's reconciliation engine enabling incremental rendering, prioritization, interruption, and concurrency. It breaks rendering into units of work processed over multiple frames.







---







### 2. What is Concurrent Rendering?







**Answer:**



Concurrent rendering allows React to pause, resume, or abandon renders to keep the UI responsive. It powers features like `startTransition` and Suspense.







---







### 3. When should you NOT use `useMemo` or `useCallback`?







**Answer:**



Overuse adds complexity and memory overhead. Use only when preventing expensive recalculations or referential equality issues in memoized children.







---







## 💻 Coding Questions







### 1. Implement `useDebounce` hook







```js



function useDebounce(value, delay) {



const [debounced, setDebounced] = React.useState(value);



React.useEffect(() => {



const id = setTimeout(() => setDebounced(value), delay);



return () => clearTimeout(id);



}, [value, delay]);



return debounced;



}



```







---







### 2. Error Boundary (Class Component)







```js



class ErrorBoundary extends React.Component {



state = { hasError: false };



static getDerivedStateFromError() {



return { hasError: true };



}



componentDidCatch(error, info) {



console.error(error, info);



}



render() {



return this.state.hasError ? <h1>Something went wrong</h1> : this.props.children;



}



}



```







---







# 9️⃣ Node.js Internals & Performance







## 🗣️ Oral Questions







### 1. Explain libuv thread pool.







**Answer:**



libuv manages async operations. CPU-heavy or blocking operations (fs, crypto) are offloaded to a thread pool (default size 4, configurable via UV_THREADPOOL_SIZE).







---







### 2. Streams vs Buffers







**Answer:**



Streams process data chunk-by-chunk, reducing memory usage. Buffers load the entire data into memory.







---







## 💻 Coding Questions







### 1. Stream a large file







```js



const fs = require('fs');



fs.createReadStream('big.txt').pipe(process.stdout);



```







---







# 🔟 Express.js Advanced Patterns







## 🗣️ Oral Questions







### 1. How do you structure large Express apps?







**Answer:**



Using layered architecture: routes → controllers → services → repositories. Avoid business logic in routes.







---







### 2. Security best practices in Express?







**Answer:**







* Helmet



* Rate limiting



* Input validation



* Avoid exposing stack traces







---







## 💻 Coding Questions







### 1. Centralized error handler







```js



app.use((err, req, res, next) => {



res.status(err.status || 500).json({ message: err.message });



});



```







---







# 1️⃣1️⃣ API & Backend System Design







## 🗣️ Oral Questions







### 1. REST vs GraphQL







**Answer:**



REST has multiple endpoints; GraphQL uses a single endpoint with flexible queries. GraphQL reduces over-fetching but adds complexity.







---







### 2. Idempotency in APIs







**Answer:**



Multiple identical requests produce the same result (e.g., PUT, DELETE).







---







# 1️⃣2️⃣ Frontend System Design (React)







## 🗣️ Oral Questions







### 1. How do you design a large-scale React app?







**Answer:**







* Feature-based folder structure



* Centralized API layer



* State management strategy (Context/Redux/Zustand)



* Code splitting







---







### 2. How do you handle frontend performance at scale?







**Answer:**







* Memoization



* Virtualization



* Lazy loading



* Web workers







---







# 1️⃣3️⃣ Testing (Often Ignored but Asked)







## 🗣️ Oral Questions







### 1. Difference between unit, integration, and e2e tests?







**Answer:**







* Unit: isolated logic



* Integration: multiple modules



* E2E: full user flow







---







## 💻 Coding Questions







### 1. React Testing Library example







```js



render(<App />);



expect(screen.getByText('Todo')).toBeInTheDocument();



```







---







# 1️⃣4️⃣ Leadership & Architecture (10+ Years)







## 🗣️ Oral Questions







### 1. How do you make architectural decisions?







**Answer:**



By evaluating trade-offs: scalability, complexity, team skill, timeline, and maintenance.







---







### 2. How do you handle technical debt?







**Answer:**



Track it explicitly, prioritize by impact, and pay it incrementally.







---







# ✅ Final Senior-Level Checklist







* Can explain **internals** clearly



* Can write **production-ready code**



* Can discuss **trade-offs** confidently



* Can mentor & influence architecture







---
