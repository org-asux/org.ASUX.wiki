#!/usr/bin/env node

var EXECCMD = require('child_process').exec;

/*	Switch to the FOLDER "cwd" (param #1)
 *	Exec "command" (param #2)
 *	On completion whether zero/non-zero exit-code.. callback "cb" (param #3)
 */
var result = function( _cwd, _command, _callback ) {
	var originalCWD = process.cwd();
	try {
		if (process.env.VERBOSE) console.log( ` OLD Working Directory was: ${process.cwd()}` );
		process.chdir( _cwd );
		// ATTENTION: Backquote in log string - It's a template-literal per ECMAScript new standard
		if (process.env.VERBOSE) console.log( ` NEW Working Directory is: ${process.cwd()}` );
	} catch (err) {
		console.error(`chdir: ${err}`);
	}

	//----------------------
	var child = EXECCMD(
	    command, function( err, stdout, stderr){
		process.chdir( originalCWD ); // why on earth would this throw?
		if(err != null){
			return _callback (new Error(err), null);
		} else if ( typeof(stderr) != "string" ) {
			return _callback (new Error(stderr), null);
		    }else{
			return _callback (null, stdout);
		    }
		} // outer IF-ELSE
	    } // function err stdout stderr
	); // EXECCMD

	// to be safe.. let's repeat 'chdir()' again here...
	process.chdir( originalCWD ); // why on earth would this throw?
}

exports.result = result;

//EoScript
