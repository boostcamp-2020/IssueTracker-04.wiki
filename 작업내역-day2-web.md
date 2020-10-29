### 프로젝트 clone

```bash
git clone [https://github.com/boostcamp-2020/IssueTracker-04](https://github.com/boostcamp-2020/IssueTracker-04)

npx express-generator
npm i

view 삭제

```

### mysql 데이터베이스 새로 생성

```sql
mysql -u root -p

CREATE DATABASE issueTracker;
아이디 및 패스워드 설정
SET GLOBAL validate_password_policy=LOW;
CREATE USER 'group4'@'%' IDENTIFIED BY '?';

GRANT ALL ON issueTracker.* TO 'group4'@'%';
FLUSH PRIVILEGES;
```

### Prettier / EsLint 설정

.eslintrc.js

```jsx
module.exports = {
  env: {
    browser: true,
    commonjs: true,
    es2021: true,
    node: true,
  },
  extends: ['eslint:recommended', 'plugin:prettier/recommended'],
  parserOptions: {
    ecmaVersion: 12,
    sourceType: 'module',
  },
  rules: {
    'prettier/prettier': [
      'error',
      { singleQuote: true },
      {
        endOfLine: 'auto',
      },
    ],
    'no-unused-vars': 'warn',
    'no-console': 'off',
    'func-names': 'off',
    'no-process-exit': 'off',
    'object-shorthand': 'off',
    'class-methods-use-this': 'off',
  },
};
```

package.json

```json
{
  "name": "server",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "node ./bin/www",
    "lint": "eslint \"**/*.js\""
  },
  "dependencies": {
    "cookie-parser": "~1.4.4",
    "debug": "~2.6.9",
    "express": "~4.16.1",
    "http-errors": "~1.6.3",
    "morgan": "~1.9.1"
  },
  "devDependencies": {
    "eslint": "^7.12.1",
    "eslint-config-prettier": "^6.14.0",
    "eslint-plugin-prettier": "^3.1.4",
    "husky": "^4.3.0",
    "lint-staged": "^10.5.0",
    "prettier": "^2.1.2"
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
  "lint-staged": {
    "*.js": "npm run lint"
  }
}
```