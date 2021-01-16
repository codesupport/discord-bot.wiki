All code contributed to the project should be tested, to do this we are using [Mocha](https://mochajs.org/) with [Sinon](https://sinonjs.org/) and [Chai](https://www.chaijs.com/) for our tests.

Before continuing with this guide I recommend you are familiar with these three frameworks.

# Test Layout
We follow a consistent layout for all our tests, the main things being: the file name matches the name of the file being tested (but suffixed with "Test"), the top level `describe` block is named the same of the class, and inner `describe` blocks are the name of the method.

## Example Layout of a Test
**File Being Tested:** `src/commands/MyCommand.ts`
```ts
class MyCommand extends Command {
    constructor() {}

    async run(message: Message, args: string[]): Promise<void> {}
}
```

**Test of File Being Tested:** `test/commands/MyCommandTest.js`
```ts
describe("MyCommand", () => {
    describe("constructor()", () => {
        // Constructor tests go here.
    });

    describe("run()", () => {
        // Run tests go here.
    });
});
```

# Stubbing Dependancies
In the code you want to test you may have dependancies (such as an API) that you do not actually want to call. You can get around this issue by stubbing the dependancy using [Sinon](https://sinonjs.org/).

**File Being Tested:** `src/commands/MyCommand.ts`
```ts
import SomeService from "../services/SomeService";

class MyCommand extends Command {
    ...

    async run(): Promise<void> {
        const test = await SomeService.doSomething();

        message.channel.send(test);
    }
}
```

**Test of File Being Tested:** `test/commands/MyCommandTest.js`
```ts
import { createSandbox, SinonSandbox } from "sinon";
import SomeService from "../../src/services/SomeService";

describe("MyCommand", () => {
    ...

    describe("run()", () => {
        let sandbox: SinonSandbox;

        beforeEach(() => sandbox = createSandbox());
        afterEach(() => sandbox.restore());

        it("calls the service", async () => {
            // We are stubbing SomeService.doService() - replacing it's logic to return "Hello World!"
            const someServiceStub = sandbox.stub(SomeService, "doService").resolves("Hello World");

            await new MyCommand().run();

            expect(someServiceStub.toBeCalled()).to.equal(true);
        });
    });
});
```