<html>
<body>
<!--StartFragment--><div><div><div><h1><span><strong>TypeScript for Automation Testers</strong></span></h1><p><span><span><strong>Course:</strong></span></span><span> JavaScript to TypeScript</span><span><br></span><span><span><strong>Target Audience:</strong></span></span><span> Manual QA and Automation QA Beginners</span><span><br></span><span><span><strong>Frameworks:</strong></span></span><span> Cypress and Playwright</span><span><br></span><span><span><strong>Prerequisite:</strong></span></span><span> Basic JavaScript knowledge</span></p><h2><span><strong>Learning Objectives</strong></span></h2><p><span>By the end of these notes, learners should be able to:</span></p><ul><li><div><div><p><span>Understand the differences between JavaScript and TypeScript.</span></p></div></div></li><li><div><div><p><span>Declare variables with appropriate data types.</span></p></div></div></li><li><div><div><p><span>Write normal and arrow functions using TypeScript.</span></p></div></div></li><li><div><div><p><span>Work with arrays, objects and interfaces.</span></p></div></div></li><li><div><div><p><span>Understand classes, inheritance and access modifiers.</span></p></div></div></li><li><div><div><p><span>Understand promises and async/await.</span></p></div></div></li><li><div><div><p><span>Use TypeScript in Cypress and Playwright automation projects.</span></p></div></div></li></ul><h1><span><strong>Index</strong></span></h1><div><div>
 
* 1 | Introduction to JavaScript and TypeScript
* 2 | JavaScript vs TypeScript
* 3 | Variables – var, let and const
* 4 | Data Types
* 5 | Arrays
* 6 | Objects
* 7 | Functions
* 8 | Arrow Functions
* 9 | Function Parameters and Return Types
* 10 | Optional and Default Parameters
* 11 | Type Aliases
* 12 | Union Types
* 13 | Interfaces
* 14 | Classes and Objects
* 15 | Constructors
* 16 | Inheritance
* 17 | Access Modifiers
* 18 | Promises
* 19 | Async and Await
* 20 | Import and Export
* 21 | Error Handling
* 22 | Generics
* 23 | TypeScript with Cypress
* 24 | TypeScript with Playwright
* 25 | Practice Questions

</div></div><p><span><span><strong>Example:</strong></span></span></p><div><pre dir="ltr"><code>class Tester {

    public name: string = "Rahul";

    private salary: number = 50000;

    protected experience: number = 5;

    display(): void {
        console.log(this.name);
        console.log(this.salary);
    }
}

let tester = new Tester();

console.log(tester.name);

// console.log(tester.salary); // Error</code></pre></div><h1><span><strong>Chapter 18: Promises</strong></span></h1><p><span>A Promise represents the eventual completion or failure of an asynchronous operation.</span></p><p><span>A Promise has three states:</span></p><ol><li><div><div><p><span>Pending</span></p></div></div></li><li><div><div><p><span>Fulfilled</span></p></div></div></li><li><div><div><p><span>Rejected</span></p></div></div></li></ol><p><span><span><strong>Example:</strong></span></span></p><div><pre dir="ltr"><code>let testResult = new Promise&lt;string&gt;((resolve, reject) =&gt; {

    let isPassed = true;

    if (isPassed) {
        resolve("Test Passed");
    } else {
        reject("Test Failed");
    }

});

testResult
    .then(result =&gt; console.log(result))
    .catch(error =&gt; console.log(error));</code></pre></div><h1><span><strong>Chapter 19: Async and Await</strong></span></h1><p><code><span>async</span></code><span> and </span><code><span>await</span></code><span> are used to work with asynchronous operations.</span></p><p><span><span><strong>Example:</strong></span></span></p><div><pre dir="ltr"><code>function getData(): Promise&lt;string&gt; {

    return new Promise((resolve) =&gt; {
        resolve("Data Received");
    });

}

async function displayData(): Promise&lt;void&gt; {

    let result = await getData();

    console.log(result);

}

displayData();</code></pre></div><p><span><span><strong>Important Points:</strong></span></span></p><ul><li><div><div><p><code><span>async</span></code><span> declares an asynchronous function.</span></p></div></div></li><li><div><div><p><code><span>await</span></code><span> waits for a Promise to settle.</span></p></div></div></li><li><div><div><p><code><span>await</span></code><span> is commonly used in Playwright automation.</span></p></div></div></li></ul><h1><span><strong>Chapter 20: Import and Export</strong></span></h1><p><span>Import and export allow us to reuse code across multiple files.</span></p><p><span><span><strong>File 1: login.ts</strong></span></span></p><div><pre dir="ltr"><code>export function login(): void {
    console.log("Login Successful");
}</code></pre></div><p><span><span><strong>File 2: test.ts</strong></span></span></p><div><pre dir="ltr"><code>import { login } from "./login";

login();</code></pre></div><p><span><span><strong>Automation Use:</strong></span></span><span> Reuse login functions, test utilities and page classes.</span></p><h1><span><strong>Chapter 21: Error Handling</strong></span></h1><p><span>Error handling helps manage unexpected errors.</span></p><h2><span><strong>Try and Catch</strong></span></h2><div><pre dir="ltr"><code>try {

    let result = 10 / 0;

    console.log(result);

} catch (error) {

    console.log("An error occurred");

}</code></pre></div><h2><span><strong>Finally</strong></span></h2><div><pre dir="ltr"><code>try {

    console.log("Test Started");

} catch (error) {

    console.log("Test Failed");

} finally {

    console.log("Test Execution Completed");

}</code></pre></div><h1><span><strong>Chapter 22: Generics</strong></span></h1><p><span>Generics allow us to create reusable components that work with different data types while maintaining type safety.</span></p><p><span><span><strong>Example:</strong></span></span></p><div><pre dir="ltr"><code>function displayData&lt;T&gt;(data: T): T {
    return data;
}

console.log(displayData&lt;string&gt;("Hello"));

console.log(displayData&lt;number&gt;(100));</code></pre></div><p><span><span><strong>Automation Example:</strong></span></span></p><div><pre dir="ltr"><code>interface ApiResponse&lt;T&gt; {
    status: number;
    data: T;
}

interface User {
    name: string;
}

const response: ApiResponse&lt;User&gt; = {
    status: 200,
    data: {
        name: "Rahul"
    }
};</code></pre></div><h1><span><strong>Chapter 23: TypeScript with Cypress</strong></span></h1><p><span><span><strong>Example: Simple Login Test</strong></span></span></p><div><pre dir="ltr"><code>describe("Login Test", () =&gt; {

    it("Verify Login", () =&gt; {

        const username: string = "admin";

        const password: string = "admin123";

        cy.visit("/login");

        cy.get("#username").type(username);

        cy.get("#password").type(password);

        cy.get("#login").click();

        cy.url().should("include", "/dashboard");

    });

});</code></pre></div><p><span><span><strong>Important Concepts:</strong></span></span></p><ul><li><div><div><p><code><span>describe()</span></code><span> – Test suite.</span></p></div></div></li><li><div><div><p><code><span>it()</span></code><span> – Test case.</span></p></div></div></li><li><div><div><p><code><span>const</span></code><span> – Variable declaration.</span></p></div></div></li><li><div><div><p><code><span>string</span></code><span> – Data type.</span></p></div></div></li><li><div><div><p><code><span>cy.visit()</span></code><span> – Open website.</span></p></div></div></li><li><div><div><p><code><span>cy.get()</span></code><span> – Find element.</span></p></div></div></li><li><div><div><p><code><span>cy.click()</span></code><span> – Click element.</span></p></div></div></li><li><div><div><p><code><span>cy.url()</span></code><span> – Get current URL.</span></p></div></div></li></ul><h1><span><strong>Chapter 24: TypeScript with Playwright</strong></span></h1><p><span><span><strong>Example: Simple Login Test</strong></span></span></p><div><pre dir="ltr"><code>import { test, expect } from '@playwright/test';

test("Verify Login", async ({ page }) =&gt; {

    const username: string = "admin";

    const password: string = "admin123";

    await page.goto("/login");

    await page.locator("#username").fill(username);

    await page.locator("#password").fill(password);

    await page.locator("#login").click();

    await expect(page).toHaveURL(/dashboard/);

});</code></pre></div><p><span><span><strong>Important Concepts:</strong></span></span></p><ul><li><div><div><p><code><span>import</span></code><span> – Import required modules.</span></p></div></div></li><li><div><div><p><code><span>test()</span></code><span> – Create a test case.</span></p></div></div></li><li><div><div><p><code><span>async</span></code><span> – Asynchronous function.</span></p></div></div></li><li><div><div><p><code><span>await</span></code><span> – Wait for a Promise.</span></p></div></div></li><li><div><div><p><code><span>page</span></code><span> – Browser page object.</span></p></div></div></li><li><div><div><p><code><span>locator()</span></code><span> – Find web elements.</span></p></div></div></li><li><div><div><p><code><span>expect()</span></code><span> – Verify expected results.</span></p></div></div></li></ul><h1><span><strong>Chapter 25: Practice Questions for Learners</strong></span></h1><h2><span><strong>A. Basic TypeScript Questions</strong></span></h2><ol><li><div><div><p><span>What is TypeScript?</span></p></div></div></li><li><div><div><p><span>What is the difference between JavaScript and TypeScript?</span></p></div></div></li><li><div><div><p><span>What is the difference between </span><code><span>var</span></code><span>, </span><code><span>let</span></code><span> and </span><code><span>const</span></code><span>?</span></p></div></div></li><li><div><div><p><span>What are the different data types in TypeScript?</span></p></div></div></li><li><div><div><p><span>What is the difference between </span><code><span>any</span></code><span> and </span><code><span>unknown</span></code><span>?</span></p></div></div></li><li><div><div><p><span>How do you declare an array in TypeScript?</span></p></div></div></li><li><div><div><p><span>What is an interface?</span></p></div></div></li><li><div><div><p><span>What is a type alias?</span></p></div></div></li><li><div><div><p><span>What is a union type?</span></p></div></div></li><li><div><div><p><span>What is the difference between normal and arrow functions?</span></p></div></div></li></ol><h2><span><strong>B. Programming Exercises</strong></span></h2><ol><li><div><div><p><span>Declare a string variable called </span><code><span>browserName</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Declare a number variable called </span><code><span>experience</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Declare a boolean variable called </span><code><span>isTestPassed</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Create an array of three browser names.</span></p></div></div></li><li><div><div><p><span>Write a function to add two numbers.</span></p></div></div></li><li><div><div><p><span>Write an arrow function to multiply two numbers.</span></p></div></div></li><li><div><div><p><span>Create an object containing employee name, age and salary.</span></p></div></div></li><li><div><div><p><span>Create an interface called </span><code><span>Tester</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Create a function to check whether a status code is 200.</span></p></div></div></li><li><div><div><p><span>Create a class called </span><code><span>LoginPage</span></code><span> with a login method.</span></p></div></div></li></ol><h2><span><strong>C. Automation Interview Questions</strong></span></h2><ol><li><div><div><p><span>Why do we use TypeScript in Playwright?</span></p></div></div></li><li><div><div><p><span>What is the purpose of </span><code><span>async</span></code><span> and </span><code><span>await</span></code><span>?</span></p></div></div></li><li><div><div><p><span>What is the purpose of interfaces in automation?</span></p></div></div></li><li><div><div><p><span>How do you define test data using TypeScript?</span></p></div></div></li><li><div><div><p><span>What are classes in Page Object Model?</span></p></div></div></li><li><div><div><p><span>What is inheritance in automation frameworks?</span></p></div></div></li><li><div><div><p><span>How do you import and export functions?</span></p></div></div></li><li><div><div><p><span>What are access modifiers?</span></p></div></div></li><li><div><div><p><span>How do you handle errors in TypeScript?</span></p></div></div></li><li><div><div><p><span>What are generics?</span></p></div></div></li></ol><p><span><span><strong>End of TypeScript Fundamentals Notes</strong></span></span></p></div></div></div><!--EndFragment-->
</body>
</html>