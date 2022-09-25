# [ Alias ]

- Component => @Component
- Hook => @Hook
- Page => @Page

# [ 폴더구조 예시 ]

```tsx=
- Component
  - Button
    - index.ts
    - Button.tsx // in Style, Type , ...
    - Button.hook.tsx
    - Button.util.tsx
  ...
```


# [ constant : SNAKE_CASE (with Capital Letter) ]

export const SUCCESS_MESSAGE = '성공!' ✅ <br />
export const successMessage ='성공!' ❌<br />

# [ variable : camelCase ]

const inputVariable ✅<br />
const InputVariable ❌<br />

# [ function : camelCase ] => 함수형

const handleClick  = () => {} ✅<br />
const handle_click = () => {} ❌<br />

# [ component : PascalCase ]

const FunctionalComponent = ({...props}) => {} ✅ <br />
const functionalComponent = ({...props}) => {} ❌ <br />

# [ Type ]

type Props = { ... } ✅ <br />
interface Props { ... } ❌ <br />

# [ CSS ]

- css : sticky vs tailwind
[discussion](https://github.com/Ajou-Play/client/discussions/6)

# [ 전역 상태 관리 ]

- 전역상태는 우선 context => 나중에 고민

# [ 서버 상태 관리 ]

- 나중에