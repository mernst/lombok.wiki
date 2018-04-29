# The Problem / Current situation

Configuring the behaviour of `@ToString`, `@EqualsAndHashCode` and `@XArgsConstructor` is done with parameters on the annotation, notably including configuring inclusions/exclusions which are done by listing field names as a string. For example:

	@ToString(exclude = "skip")
	public class Example {
		int a;
		int skip;
		Object skipNullWouldBeNice;
	}

Lombok is smart enough to generate compile-time errors if you make a typo in your 'stringly typed' name, but your IDE is not going to help you auto-complete this stuff; kinda ugly.

Separately, sometimes you want to configure something on a per-field basis. For example, a common lombok request is to skip fields with null values for the `@ToString` code. However, that really makes no sense at the `@ToString` level: That's a setting that applies per field. Optimally you should be able to configure it per field.

# The solution

	public class Example {
		int a;
		@ToString.Exclude int skip;
		@ToString.Include(skipNull = true) Object skipNullWouldBeNice;
	}

In depth:

* `@ToString`, `@EqualsAndHashCode`, and a new `@SomeArgsConstructor` would all gain 3 inner annotations: `@ToString.Only`, `@ToString.Include`, and `@ToString.Exclude`.
* `Only` means: Include all so marked members, exclude everything else. It is a warning if a non-`Only` marked item has an `Include` or `Exclude` annotation on it (and those remain excluded).
* `Only` and `Exclude` have no parameters.
* `Include` is the one that contains all the settings and functions as a mix of 'include this' and 'let me configure behaviours like skip null'. It __CAN__ be applied to methods! (At least, for `@ToString` and `@EqualsAndHashCode`).
* Putting an `Include` without arguments on a field that would be included anyway generates a warning ('this is useless').
* You still have to annotate the class with `@ToString` or what not. Annotating any member with `@Only`/`@Include`/`@Exclude` without the appropriate annotation being on the class is a warning ('this is useless').
* An annotated method is just like a field: For example, if you annotate a method with `@EqualsAndHashCode.Include`, and that method returns, say, an array, the generated code uses `Arrays.equals` and `Arrays.hashCode` to calculate equals/hashcodes, exactly the same way as how lombok deals with fields of array types. Annotated methods must either be instance methods with no args, or a static method with no args, or a static method with 1 arg, of the class's own type. They must not throw any exceptions (you can use `@SneakyThrows` if you must).

# Use cases and the new-style solution to it

## Custom toString rendering

	@ToString public class Example {
		List<Student> students;
		@ToString.Include(name = "students") private String renderStudents() {
			return students.stream().map(Student::getName).collect(Collectors.joining(", ");
		}
	}

Note how this style eliminated 'stringly typing'. The render method replaces the field as they have the same name, and explicit includes win out over default includes.

## JPA unid-based equality

	@EqualsAndHashCode public class Example {
		@EqualsAndHashCode.Only int unid;
		String name;
		int anotherField;
		double lotsMoreFields;
	}

## Generate a constructor with a custom selection of fields

	@SomeArgsConstructor public class Example {
		@SomeArgsContructor.Include int foo;
		int thisWouldNotBePartOfIt;
	}

Here `@Include` and `@Exclude` are your only options (there is no `@Only`), only fields can be annotated, it is an error if no fields are so annotated. This feature only lets you make 1 such constructor; we don't foresee a solution that is still sufficiently readable and 'nice' and yet can cater to the exotic situation of wanting to generate multiple custom constructors.

# More ideas

- `@*.Only` is rather ugly as it repeats the per-class setting "do not include fields by default" on every field. The following alternatives come to mind:
  - `@ToString.Exclude` on the class
  - `@ToString(excludeByDefault=true)` on the class
  - `@ToString(of={})` on the class (only `of={}` is allowed together with the annotation based field configuration)

- Sometimes, the order is important and then the replacement of fields by methods is not perfect as fields are usually grouped at the beginning of the class. If we had something like `@*.Replaced`, the order could be preserved. Alternatively, whenever there's an explicitly included member winning out over default includes (like in the `renderStudents` example above), the winning member takes the position of the loser.

- Instead of a single `@SomeArgsConstructor`, there could be three annotations `@Custom*Constructor`, each working just like the original one, but allowing customization via `@*.Include` and `@*.Exclude`. This would cover all common cases like "all-but-one-args-constructor" and "required-args-plus-one-field-constructor". This style also allows putting annotations on constructor parameters.

# References

TODO: Review pull request https://github.com/rzwitserloot/lombok/pull/1492

More discussion: https://groups.google.com/forum/?hl=en#!topic/project-lombok/YC-eo2_XmsI
