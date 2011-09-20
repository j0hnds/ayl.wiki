Implementing an asynchronous engine is relatively straightforward.

First, implement a Ruby class that provides the following public methods:

    class MyEngine
      #
      # Return true if this engine provides asynchronous support (engines can be synchronous)
      #
      def asynchronous?
        ...
      end

      # 
      # Return true if this engine is currently connected. The definition of connected
      # will depend on how the engine is implemented. With beanstalkd, for example, if
      # the engine has successfully connected to the beanstalk server, this method
      # would return true.
      # 
      def is_connected?
        ...
      end

      # 
      # Submits an instance of an Ayl::Message to the engine.
      #
      def submit(message)
        ...
      end

    end

Then, inform Ayl of your engine implementation:

    Ayl::Engine.add_engine MyEngine.new

Now, Ayl will use your engine to submit messages for asynchronous processing.