Here a few tweaks that I made in the code referring to jquery-ui effects implementation to execute custom animations:

An object is declared to hold the custom animation effect definitions. The function `_defineTransition` adds the required function definition to the `effects` object.

    (function ($){
 	    
            
	    $.mobile.effects = {}; 

	    $.mobile._defineTransition = function( name, mode, effect ){
                
                $.mobile.effects[ name ] = effect;
                $.mobile.effects[ name ].mode = mode;
                return effect;

            }
    
    })(jQuery);

Here I consider the fade animation of the jquery-ui as an example and add its definition to the `effects` object defined earlier.

    (function ($){
        
        $.mobile._defineTransition( "fade", function( element, options, callback ) {
        
            var show = options.mode === "show";
            $( element )
                .css( "opacity", show ? 0 : 1 )
                .animate( {
                    opacity : show ? 1 : 0
                 }, {
                    queue: false,
                    duration: options.duration,
                    easing: options.easing,
                    complete: callback
            });
        
         });

     })(jQuery);

Extending the jquery prototype to make custom animation declaration simpler

    $.fn.extend({

       animateCustom: function( name, options, callback){
        
        if ( name === "fade" ){

            $.mobile.effects.fade( this, options, callback );
        }
    });

A transition can be simply executed using the following code:

    $("#popupBasic").animateCustom(
        "fade", {
            mode:"show",
            duration:1000,
            easing:"swing"
        },
        function(){
            alert("Done!");
        }
    );

Major tasks to be done:

* pre animation cleanup
* post animation cleanup
* serial and concurrent transitions
* handling of events associated with page or dialog transitions
* deprecation of non essential functions
* fallback handling
* interaction with popup and page navigation code