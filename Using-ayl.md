The following is a quick example of using ayl in your code. This example is engine-agnostic. In fact, the default engine will simply execute your code synchronously. Once you have decided on the engine to use, ayl-beanstalk, or some other engine, the only thing that will change is the configuration of your engine. All other application code will remain the same.

Let's say you have a static method on a class that takes a long time to run and can be executed asynchronously from the rest of your application. The following is an example of such a class.

    class ClassWithLongRunningMethod

      def self.long_running_method(argument1, argument2)
        ... # The code for the method
      end

    end

To execute the method as usual, you would use

    ClassWithLongRunningMethod.long_running_method('arg1', 'arg2')

To execute the method asynchronously, require ayl before your class definition:

    require 'ayl'

    class ....

then invoke the method like:

    ClassWithLongRunningMethod.ayl_send(:long_running_method, 'arg1', 'arg')

The method will be invoked asynchronously using the default queuing parameters. If you would like more control over how the asynchronous operation is performed, you can use the alternate form of the method to provide the arguments supported by the engine of your choice.

    ClassWithLongRunningMethod.ayl_send_opts(:long_running_method, { :priority => 12, :delay => 5 }, 'arg1', 'arg')

As noted above, if you have installed only 'ayl', the code above will actually be run synchronously because no asynchronous engine has been specified. See [ayl-beanstak]([https://github.com/j0hnds/ayl-beanstalk) for an example of how asynchronous options might be used.