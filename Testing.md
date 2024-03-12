# Testing

The Community Toolkit makes it easy to test your components.

Each component is templated with a `./tests/` folder which contains a shared project which can handle both Unit Tests and UI tests. This project is equipped with a [source-generator enhanced set of tools](https://github.com/CommunityToolkit/Tooling-Windows-Submodule/tree/main/CommunityToolkit.Tooling.TestGen) that does the heavy lifting for you.

Simply write your tests and they'll be run against all available platforms. For now, this includes both UWP and WinAppSdk, but may be expanded to more platforms in the future.

## Running Tests

Before running tests, be sure to build the solution first to discover the generated tests.

Tests can easily be run from Visual Studio by opening the `Test Explorer` pane from the `Test` menu. Then just click the Double-Run/Play icon within the pane to run the tests. This will also deploy and run all tests.

To run a specific set of tests (or individual test), just click on the branch within the tree and click the single run/play icon instead.

## Writing a Test

Adding a new unit test is the same as adding any MSTest. There are plenty of existing examples within the repo to show various operations at work. 

For the full list of examples and best practices provided in the test template, see the [Example test class](https://github.com/CommunityToolkit/Tooling-Windows-Submodule/blob/main/ProjectTemplate/tests/ExampleProjectTemplateTestClass.cs) from our tooling.

### Standard unit tests

If you don't require UI access, mark your test method with `[TestMethod]` for a standard unit test. They'll run as normal MSTest unit tests.

### Running test code on the UI thread 

Our tooling provides both the `VisualUITestBase` class and the `UIThreadTestMethod` attribute to help you write UI tests.

If you need the component to be fully realized within the UI, perform layout, or access the Visual Tree, you may want to inherit your test class from `VisualUITestBase`.

The UIThreadTestMethod automatically dispatches to the UI for us to work with UI objects:

```cs
[UIThreadTestMethod]
public void SimpleUIAttributeExampleTest()
{
    var component = new MyComponent();
    Assert.IsNotNull(component);
}
```

The UIThreadTestMethod also handles async test methods as you'd expect:
```cs
[UIThreadTestMethod]
public async Task SimpleUIAttributeExampleTestAsync()
{
    await Task.Delay(500);

    var component = new MyComponent();
    Assert.IsNotNull(component);
}
```

### Testing a control directly in the Visual Tree

By declaring a XAML FrameworkElement as a test method parameter, the UIThreadTestMethod will:
1. Execute on the UI thread.
2. Automatically instantiate the declared FrameworkElement type with a parameter-less constructor.
3. Load the FrameworkElement into the Visual Tree.
4. Provides the constructed instance to your test.

This lets us test a control as it would behave within an actual application. The page will already be loaded by the time your test is called.

```cs
[UIThreadTestMethod]
public void SimpleUIExamplePageTest(ExampleMyComponentTestPage page)
{
    // You can use the Toolkit Visual Tree helpers here to find the component by type or name:
    var component = page.FindDescendant<MyComponent>();

    Assert.IsNotNull(component);

    var componentByName = page.FindDescendant("ProjectTemplateControl");

    Assert.IsNotNull(componentByName);
}
```

### Using UIThreadTestMethod with DataRow

> See [Tooling-Windows-Submodule/176](https://github.com/CommunityToolkit/Tooling-Windows-Submodule/issues/176) for tracking.

The `UIThreadTestMethod` does not yet support forwarding the `[DataRow]` attribute to the underlying test. 

 If you need to use `[DataRow]` with a UIThreadTestMethod, you can use `[TestMethod]` instead, and manually invoke the `VisualUITestBase` to handle your needs:

 ```cs
  [TestMethod]
  [DataRow(0), DataRow(1), DataRow(2)]
  public async Task ComplexAsyncUIExampleTest(int value)
  {
      await EnqueueAsync(() =>
      {
          var component = new ProjectTemplate_ClassicBinding();
          Assert.IsNotNull(component);
      });
  }
 ```

 To use `[DataRow]` while loading a control into the Visual Tree:
 ```cs
  [TestMethod]
  [DataRow(0), DataRow(1), DataRow(2)]
  public async Task ComplexAsyncLoadUIExampleTest(int value)
  {
      await EnqueueAsync(async () =>
      {
          // Create a new FrameworkElement
          var component = new ProjectTemplate_ClassicBinding();
          Assert.IsNotNull(component);
          Assert.IsFalse(component.IsLoaded);

          // Load the FrameworkElement into the Visual Tree for testing
          await LoadTestContentAsync(component);
          Assert.IsTrue(component.IsLoaded);

          // Test code goes here
          // TODO

          // Unload the FrameworkElement from the Visual Tree
          await UnloadTestContentAsync(component);
          Assert.IsFalse(component.IsLoaded);
      });
  }
 ```

## Good Testing Practices

Remember, a well-written test:
- Tests a single concern at a time.
- Covers both success and failure scenarios to ensure the component aligns with an expected state.
- Ensures self-consistency. The test itself stays in a state that doesn't produce false positives.
- Is fast, repeatable and deterministic.
- Only tests what the component does, not what its dependencies do. Mock component dependencies where needed.


When fixing a bug, it's highly recommended to write a unit test which reproduces the bug first. This allows anybody to validate with certainty that:
1) The reported bug was present.
2) A given code change fixes the bug.

Find more in the general [.NET Unit Testing best practices](https://docs.microsoft.com/dotnet/core/testing/unit-testing-best-practices) documentation.
