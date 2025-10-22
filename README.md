# wg-random-name 随机姓名生成器 (Random Name Generator)

一个功能强大的中文随机姓名和昵称生成器，支持生成各种类型的随机名称。

## 特性

-   🎯 **随机昵称生成** - 生成有趣的随机昵称
-   👨‍👩‍👧‍👦 **姓名生成** - 支持男性、女性和通用姓名生成
-   🏮 **中文支持** - 完全支持中文姓氏和名字
-   📚 **丰富词库** - 包含大量的形容词、名词和姓氏数据
-   🔧 **灵活配置** - 支持单姓和复姓选择
-   📦 **轻量级** - 无外部依赖，体积小巧
-   🔷 **TypeScript 支持** - 完整的类型定义和接口支持
-   🌐 **多模块格式** - 支持 ESM、CJS、UMD 多种模块格式

## 安装

```bash
npm install wg-random-name
```

## 使用方法

### TypeScript / ES6 模块导入

```typescript
import randomName, { RandomName, IRandomName } from "wg-random-name";

// 使用默认实例
console.log(randomName.getNickName()); // 输出: "快乐的小猫咪"
console.log(randomName.getName()); // 输出: "张伟强"

// 创建新实例
const generator: RandomName = new RandomName();
console.log(generator.getFemaleName()); // 输出: "李美丽"

// 使用接口类型
const nameGenerator: IRandomName = new RandomName();
const nickname: string = nameGenerator.getNickName();
```

### JavaScript ES6 模块导入

```javascript
import randomName, { RandomName } from "wg-random-name";

// 使用默认实例
console.log(randomName.getNickName()); // 输出: "快乐的小猫咪"
console.log(randomName.getName()); // 输出: "张伟强"

// 创建新实例
const generator = new RandomName();
console.log(generator.getFemaleName()); // 输出: "李美丽"
```

### CommonJS 导入

```javascript
const randomName = require("wg-random-name").default;
const { RandomName } = require("wg-random-name");

console.log(randomName.getMaleName()); // 输出: "王建国"
```

### UMD 浏览器引入

```html
<!-- 通过 CDN 引入 -->
<script src="https://unpkg.com/wg-random-name/dist/index.umd.js"></script>

<!-- 或者本地引入 -->
<script src="path/to/wg-random-name/dist/index.umd.js"></script>

<script>
    // 全局变量 RandomNameGenerator 可用
    const randomName = new RandomNameGenerator.RandomName();

    console.log("随机昵称:", randomName.getNickName());
    console.log("随机姓名:", randomName.getName());
    console.log("男性姓名:", randomName.getMaleName());
    console.log("女性姓名:", randomName.getFemaleName());

    // 也可以使用默认导出的实例
    console.log("默认实例:", RandomNameGenerator.default.getNickName());
</script>
```

## API 文档

### 接口: IRandomName

TypeScript 接口定义，描述了随机姓名生成器的契约。

```typescript
interface IRandomName {
    nickHeader: string[];
    nickFoot: string[];
    femaleNameItems: string[];
    maleNameItems: string[];
    familyNameItemsSin: string[];
    familyNameItemsSur: string[];
    allName: string[];
    familyNameItemsAll: string[];

    getNickHeader(): string;
    getNickFoot(): string;
    getNickName(): string;
    getFamilyName(sur?: boolean): string;
    getFemaleName(sur?: boolean): string;
    getMaleName(sur?: boolean): string;
    getName(sur?: boolean): string;
}
```

### 类: RandomName

实现了 `IRandomName` 接口的具体类。

#### 方法

##### `getNickName(): string`

生成随机昵称，由形容词前缀和名词后缀组成。

```javascript
randomName.getNickName(); // "温柔的小兔子"
```

##### `getName(sur?: boolean): string`

生成随机姓名（不区分性别）。

-   `sur` (可选): 是否包含复姓，默认为 `true`

```javascript
randomName.getName(); // "欧阳明华" (包含复姓)
randomName.getName(false); // "李明" (仅单姓)
```

##### `getFemaleName(sur?: boolean): string`

生成随机女性姓名。

-   `sur` (可选): 是否包含复姓，默认为 `true`

```javascript
randomName.getFemaleName(); // "司马婉儿"
randomName.getFemaleName(false); // "王美丽"
```

##### `getMaleName(sur?: boolean): string`

生成随机男性姓名。

-   `sur` (可选): 是否包含复姓，默认为 `true`

```javascript
randomName.getMaleName(); // "诸葛亮明"
randomName.getMaleName(false); // "张伟"
```

##### `getFamilyName(sur?: boolean): string`

获取随机姓氏。

-   `sur` (可选): 是否包含复姓，默认为 `true`

```javascript
randomName.getFamilyName(); // "欧阳"
randomName.getFamilyName(false); // "李"
```

##### `getNickHeader(): string`

获取随机昵称前缀（形容词）。

```javascript
randomName.getNickHeader(); // "快乐的"
```

##### `getNickFoot(): string`

获取随机昵称后缀（名词）。

```javascript
randomName.getNickFoot(); // "小猫咪"
```

## 使用示例

### TypeScript 批量生成示例

```typescript
import randomName, { RandomName, IRandomName } from "wg-random-name";

// 生成10个随机昵称
const nicknames: string[] = [];
for (let i = 0; i < 10; i++) {
    nicknames.push(randomName.getNickName());
}
console.log("随机昵称:", nicknames);

// 生成男女姓名各5个
const maleNames: string[] = [];
const femaleNames: string[] = [];

for (let i = 0; i < 5; i++) {
    maleNames.push(randomName.getMaleName());
    femaleNames.push(randomName.getFemaleName());
}

console.log("男性姓名:", maleNames);
console.log("女性姓名:", femaleNames);
```

### JavaScript 批量生成示例

```javascript
import randomName from "wg-random-name";

// 生成10个随机昵称
for (let i = 0; i < 10; i++) {
    console.log(randomName.getNickName());
}

// 生成男女姓名各5个
console.log("男性姓名:");
for (let i = 0; i < 5; i++) {
    console.log(randomName.getMaleName());
}

console.log("女性姓名:");
for (let i = 0; i < 5; i++) {
    console.log(randomName.getFemaleName());
}
```

### TypeScript 自定义生成器

```typescript
import { RandomName, IRandomName } from "wg-random-name";

class CustomNameGenerator extends RandomName {
    // 可以扩展或重写方法
    public getCustomName(): string {
        return `${this.getNickHeader()}${this.getFamilyName(false)}`;
    }

    // 生成指定数量的姓名
    public generateNames(
        count: number,
        includeCompoundSurname: boolean = true
    ): string[] {
        const names: string[] = [];
        for (let i = 0; i < count; i++) {
            names.push(this.getName(includeCompoundSurname));
        }
        return names;
    }
}

const customGenerator: CustomNameGenerator = new CustomNameGenerator();
console.log(customGenerator.getCustomName()); // "快乐的张"

const names: string[] = customGenerator.generateNames(5, false);
console.log("生成的姓名:", names);
```

## 数据统计

-   **昵称前缀**: 349 个形容词
-   **昵称后缀**: 327 个名词
-   **单姓**: 504 个常见姓氏
-   **复姓**: 60 个复姓
-   **女性名字**: 80 个常用字
-   **男性名字**: 80 个常用字

## 许可证

ISC License

## 贡献

欢迎提交 Issue 和 Pull Request！
