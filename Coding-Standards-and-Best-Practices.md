# Indentation and Formatting
* Use a 4-space indent, no tabs, and no mixed-tabs-and-spaces (no emacs default).
* Pretend you're writing Python even if you're not (indent).
* Use the Perl standard for curly brace placement:
  * Many of us used a different standard before we came here too, but please use this one.
  * It avoids adding unnecessary vertical space to the code, and consistency is good.

    ```
    if ($condition) {
        # code here
    }
    ```

* One line of code should do only one thing, this makes it easier to debug and to read.
* White space is nice for grouping blocks of code
  * ...but too much space just means less code will be on the page at once, and makes code harder to read.

# Comments
* Comments are great when they add clarity.
* Comments are bad when they add noise.
* It's better to make code readable than write comments explaining why it's unreadable.
* Clearly structured code is better than comments and docs explaining poorly structured code.

# Boilerplate
* Adding text to a source module which does nothing and says nothing obscures what is important.
* Read Edward Tufte.
* Boilerplate is bad, remove it where you find it.

# Obsolete and Deprecated Code
* When code is obsolete, don't leave it in the source file.  That's one reason why we have version control systems.
* When code is deprecated...
  * Flag it with comments (if you don't have the time to clean it up).
  * Clean it up: find all the places that use it and remove it (often easier).

# Naming
* Use the Perl standard for class names: `MyClass::IsNamed::LikeThis`, as opposed to `NEVER::Like_This`
* Use the Perl standard for method and variable names `$all_lower_case`, as opposed to `$NOt_This_plEASe`.
* Use long names for package variables, or variables which have meaning in a large section of code.
* Use shorter names for variables which have meaning only in a short section of code.

# Committing
* Commit only things which compile, and do not break anything which previously existed.
* Besides that, commit early, and commit often.
* Once your tool is in use by others, or by pipelines, having a test becomes important, but don't wait to have a test to commit an isolated tool.
* You don't have to have something that is perfect, just something which does not drag the system backwards.
* Commit messages should have a first line summarizing the commit (which should be less than 50 characters), and further explanation should be in subsequent paragraphs (up to 80 characters per line).
* When your change should be mentioned in the changelog for the next snapshot, put `CHANGELOG:` before the line/paragraph in the commit message which should be included.

# Warnings and Errors
* Warnings should tell the **user** that something may be amiss.
* Don't emit a warning to tell the user something that only a developer should care about.
  * If you do, users will ignore everything or have generalized anxiety about your program.
* Errors should be used when something is definitely amiss.
* Throw exceptions for exceptional cases, and return false when it's actually normal for a null answer to come from a method.
* Use `return;` instead of `return undef;`
  * The problem is that `return undef` will be true in list context, because it is a one item list with a null value.
* Fail fast:
  * It's better to exit early because parameters are wrong before you've bsubbed jobs, allocated disk, and pulled a ton of data from the database.
* Fail clearly:
  * If something is broken that the user can handle, tell them what happened, and lead them toward handling it.
  * If something has gone wrong in a part of the system a developer must handle, include a call stack so they can actually figure it out, *and* tell the user to contact a dev.
* Instead of `print STDERR`, consider using `$self->status_message`, `$self->debug_message`, `$self->warning_message`, or `$self->error_message`.
  * This allows the message to go to different places in different configurations (testing/production, etc.). Simply call the function instead of printing, and let the function take care of the formatting (prepending ERROR/timestamp, etc) and the routing of the message (e.g. to logstash).
  * For example, `debug_message` is nice if the average user doesn't need to see it when using the tool on the command line. In our configuration, it is turned on by default in builds but off by default on the command line.
* Take advantage of Carp error reporting package
  * `confess` if an error occurs in your module
  * `croak` if the caller passed in something wrong

# Where To Put Code
* The definitive guide can be found [here](https://gscweb.gsc.wustl.edu/wiki/Where_To_Put_Analysis_Software_Modules).
* Make things with the intention of committing a sharable extension to the system.
  * Starting with an empty tool is great, even if you replace it, move it, or toss it before pushing it to the repository.
* Components that work on files and generate files, but otherwise work independently of the system, go in `Genome::Model::Tools`.
  * Put the "brand" at the top, i.e. `Genome::Model::Tools::Pcap` not `Genome::Model::Tools::Assembly::Big::Parallel::3730And454::Pcap`.
* Components that interact with the domain model objects (samples, instrument-data, patients, libraries, disk, users) go in their own command tree (`Genome::*::Command`)
* Components that are part of, or work on the results of, specific pipelines, go in `Genome::Model::$type::Command` (whether they work on models, builds, model-groups, or sets of any of these).
* Components that work on models, processing-profiles, builds, etc. at a generic/infrastructural level are treated like commands that work on domain entities above (i.e. `Genome::Model::Build::Restart`, etc.)
* Components that are site-specific should go under `Genome::Site::WUGC::*`.
* C, Java, Python, R code, should be linked with a module in the Genome tree that will be the entry-point for it.
  * R libraries are next-to a `.pm` which manages calling into the R code with a normal tool API.

# Tests
* For `Genome/Foo/Bar.pm` make `Genome/Foo/Bar.t`
  * if you have three tests, make `Genome/Foo/Bar-somename.t` `Genome/Foo/Bar-anothernane.t` `Genome/Foo/Bar-yetanothername.t`
* Turn on "no commit" and "dummy ids" just in case.
```
$ENV{TEST_MODE} = 1;
$ENV{UR_DBI_NO_COMMIT} = 1;
$ENV{UR_USE_DUMMY_AUTOGENERATED_IDS} = 1;
```
* Avoid using mock objects.
  * They are notoriously hard to debug.
  * They do not stay in sync with the real class, and hide problems.
  * Instead, make real objects inside of the test, using the dummy ids system.
* Unit tests are for small-scope things, while test models ensure pipeline consistency.
* Consistency testing is the easiest test to write: use the component and see that the results diff vs. some previous answer without changes.
  * Being smart will probably fail, so don't waste too much time on it.
  * Testing for the change that you didn't expect would happen is just as important as testing for the thing that you knew could go wrong.
* Test data
  * Don't test on more data than is necessary, since this is slow.
  * Put test data next-to the test if it is small.
  * Put test data on the network if it is big (`/gsc/var/cache/testsuite/data`).
    * If you need test data on the network (for a multi-process workflow test) put it in `/gsc/var/cache/testsuite/running-testsuites`.
  * Put test results in `/tmp` using `Genome::Utility::FileSystem` to get a tempdir.
  * Do **not** expect that the test is being run from a particular directory.
  * Do **not** write files to the current directory (`pwd`).
* Make your tests simple.
  * A test should read like a story.
  * Tests are meant to be read by someone unfamiliar with the code (so they can know immediately how the code is broken).
  * Don't make a component testing framework (too complicated!).

# Writing Code In General
* The best route to flexibility and scalability is simplicity, not complexity
  * Before you add a ton of code to something, ask yourself if there is a way to solve the problem by making which is rigid simpler
  * The smarter you had to be to write and understand something, the more fragile it is
* Don't support obscure old functionality no one wants, when you can eliminate the need for it instead
* Rather than do a bunch of correctness checking by overriding `create()`, override `__errors__` to check for correctness
* Avoid overriding `create()` in general if you can
* The `delete()` method should delete things which `create()` is overridden to `create()`, but should not automatically cascade
* Make methods and properties private by convention by starting their names with underscores `_everywhere_you_can`: it makes the public API easier to digest if it is small
* Don't write your own accessors
* Don't make unnecessary private accessors with public wrappers unless you need them
* Don't make changes which make things slow
* Imagine yourself explaining whatever you have made to someone, and imagine that conversation being as short and clear as possible

# Writing Class Definitions
* Give the class a name which makes sense globally (being under `Genome::`, it gets to make sense globally in the context of genomics)
* A class name is the name for the type for a single object of that class
  * Don't put the word "Class" in it
  * Don't put the word "Object" in it unless it's an abstract class and you've really thought about it
  * Don't put the words "Data", "Utility", or any other non-descriptive word (all of your objects contain data and are hopefully useful)
* Don't add unnecessary indirection just because you can
  * The evil twin of "encapsulation" is named "obfuscation": be sure you're adding clarity and not removing it
* Don't make unnecessary inheritance just because you can
  * A base class with too much responsibility is bad, but so is a pile of sub-classes which could have been eliminated by making one option on the base class configurable
  * Delegation is better than inheritance in most cases
  * Subclassing based on an attribute leads to a requirement for combinatorial subclasses
  * Subclassing fish by color, size and happiness gives you `Fish::Big::Red::Happy`
  * This will make me and others cry
* Don't use `sub{}` with calculated properties in a class definition, use a named, non-anonymous, subroutine in the package
* Use carefully selected data types for non-object properties
  * Even though UR will currently let you use `is => "Monkey"`, please don't
  * If your data type is not a real class, select a primitive type from under UR/Value
  * `is => "Text"` is okay because there is a `UR::Value::Text` class defined
  * An upcoming iteration will require that we clean up all violations of this and tighten constraints

# Writing Commands
* Use `$self->status_message($text)` instead of `print()` to get output to `STDOUT`
* Use `$self->warning_message($text)` or `error_message()` instead of `print()` to get output to `STDERR`
* Specify `valid_values` on commands which have a finite set of valid values when you can
* Make commands which can work on "many" of the same input, even if working on one is the default case
* Rather than do a bunch of correctness checking by overriding `create()`, override `__errors__` to check for correctness.
* Rather than do a bunch of correctness checking by overriding `execute()`, override `__errors__` to check for correctness.
* Declare whether properties of a command are inputs, params or outputs, even though you don't have to
  * Old commands didn't have these, but the workflow and model/build process appreciate the distinction
  * The need to clean all of this up will come soon
* Use `$obj->__display_name__` when identifying an object to the user in output
* If a command takes an object as a parameter or input, declare it as such and use Nate's new `Genome::Command::Base`
  * This allows us to gradually expand how users can specify database entities in a consistent way
  * You can override methods in that class to say how it is described on the command-line
* Use `-` for a standard value on parameters which take a filename which might be `STDIN` or `STDOUT`
* Use an empty string to represent empty values, not the text string `UNDEF`, `EMPTY`, `NONE`, `NULL`: use "" or ''
  * While Perl distinguishes between `undef` and an empty string, Oracle considers an empty string and a `NULL` value to be the same, as does UR
  * Perl also does this when using data as hash keys, which is why UR does it `$hash{undef}` is the same as `$hash{""}` because keys are **always** strings
  * A simple for loop can prevent people from having to do a bunch of scripting to use the tool
* Use the new option in `Genome::Command::Base` to turn-on user verification of inputs rather than coding it into `execute()`
* As mentioned above: if a command takes a text string or file path, use the data types under `UR::Value::*`
  * Do this even though UR will take `Monkey`, `Banana`, `Taco`, or `VARCHAR2` and not care with current setting
  * This will allow us to get better type checking in place, and eventually eliminate `Monkeys`, `Bananas` and `Tacos`
* Don't make the base class for a command the same as the class which delegates to it
  * For example, `Genome::Model::Tools::Fasta` is a delegator which delegates to a tree of sub-commands.
  * If those commands need a common base class, make it `Genome::Model::Tools::Fasta::Base`, so the delegator isn't doing double-duty
* UR doesn't expect that objects pass constraints at `create()` time, just at commit time, so don't constrain early
  * Use the `__errors__` method as mentioned above
  * Objects should be creatable, checkable for errors, and correctable interactively if they will be build-able in user interfaces without a lot of work
  * Only sufficient data to resolve an object's identity are require at construction
  * `__errors__` is checked before commit, and also before `execute()`, though the later is only concerned with errors on inputs and params
* Give the user a doc line in the class and the properties
  * Even a bad, short description is better than nothing
  * These modules are your face to the world, and your reputation among users

# Robustness
* When generating file-based results:
  * Generate the results in a temporary location related to your process
  * Move the results in place afterward
    * If you can use `/tmp`, do so (use `Genome::Utility::FileSystem` to get a tempdir)
    * If your data is too big for `/tmp`, use a subdir of your allocated disk named for your process (`UR::Context::Process->current->id` is a great name), the `mv` to the final location
    * If you use `/tmp`, move the data to network disk into a tempdir like the above, then move the data to its final location so the change happens in a nearly-atomic way
* When doing long-running processing
  * Gather database data you need then disconnect from the database
  * Emit status messages so it is clear where your process is to someone reading the logs
  * Use `Genome::Utility::FileSystem` to check exit codes, output files, etc.
* Size
  * Breaking a process into smaller units:
    * Reduces latency during testing
    * Adds overhead in exchange for possibly fitting into unused blades
    * Does not overall reduce resource consumption
    * Helps if the units require less resources: they can run on more blades
    * Hurts if the intermediate results must be merged on network disk, or in a way which is CPU-intensive
    * Helps if you are waiting for just one job to finish (testing, etc.)
    * Helps with fault tolerance as long as the units are individually restartable
    * Hurts with fault tolerance if they units are **not** individually restartable
