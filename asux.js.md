`
#!/usr/bin/env node

var CmdLine = require('commander');
var PATH = require('path'); // to help process the script-file details.
var fs = require("fs");
var EXECUTESHELLCMD = require( __dirname + "/ExecShellCommand.js");
console.log( 'EXECUTESHELLCMD ="'+ EXECUTESHELLCMD +'"' );

//==========================
console.log('1: code for this script is in "%s"', __dirname);
console.log('2: code for this script is in "%s"', PATH.dirname(require.main.filename));
console.log('3: code for this script is in "%s"', process.env.INIT_CWD ); // works best for modern Node.JS
console.log('4: code for this script is in "%s"', process.cwd() );
console.log('this Node.JS script file is "%s"', __filename)
// console.log('this Node.JS script file is "%s"', arguments.callee.toString())

//==========================
CmdLine
  .version('1.0', '-v, --version')
  .usage('[options] <commands ...>')
  .option('--verbose', 'A value that can be increased by repeating', increaseVerbosity, 0)
	;

//==========================
/* attach options to a command */
/* if a command does NOT define an action (see .action invocation), then the options are NOT validated */
/* For Git-like submodule commands.. ..
 *	When .command() is invoked with a description argument, no .action(callback) should be called to handle sub-commands.
 *	Otherwise there will be an error.
 *	By avoiding .action(), you tell commander that you're going to use separate executables for sub-commands, much like git(1) and other popular tools.
 *	The commander will try to search the executables in the directory of the entry script (if this file is TopCmd.js) for names like:- TopCmd-install.js TopCmd-search.js
 *	Specifying true for opts.noHelp (see noHelp)  will remove the subcommand from the generated help output.
*/

CmdLine
  .command('yaml <dir>', 'read/query/list/replace/delete content from YAML files', { isDefault: false, noHelp: true } )
  .option('-r, --recursive', 'Remove recursively')
	;

CmdLine
  .command('aws', 'a large family of commands to interact with AWS components like CloudFormation, API-Gateway & Lambda functions', {isDefault: false, noHelp: true} )
	;

//==========================
// Custom HELP output .. must be before .parse() since node's emit() is immediate

CmdLine.on('--help', function(){
  console.log('')
  console.log('Examples:');
  console.log('  $ %s --help', __filename);
  console.log('  $ %s --version', __filename);
  console.log('  $ %s --verbose yaml .. ..', __filename);
  console.log('  $ %s --no-verbose aws cfn .. ..', __filename);
});

/* If you want to display help by default (e.g. if no command was provided)..
 * WARNING!!!!!! This clashes with --list being default behavior (see above)
 */
if (!process.argv.slice(2).length) {
  CmdLine.outputHelp(showHelpInRedColor);
}
	//Used in line above.  Display the help text in red on the console
	function showHelpInRedColor(txt) {
		return colors.red(txt); 
	}

//==========================
/* execute custom actions by listening to command and option events.
 */

CmdLine.on('option:verbose', function () {
  process.env.VERBOSE = this.verbose;
});

// Show error on unknown commands
CmdLine.on('command:*', function () {
  console.error('Invalid command: %s\nSee --help for a list of available commands.', CmdLine.args.join(' '));
  process.exit(1);
});

//==========================
CmdLine.parse(process.argv);

//==========================


//-------------------
if ( __dirname != "."  ) {
	console.log("you **WERE** in the directory: '%s'", pwd)
	cd __dirname
	// COMMENT: Must switch to root of org.ASUX project working folder - to fetch sub-projects
	console.log("switched to directory: '%s'", pwd);
}else{
	console.log("You are running from where this Node.JS Script is.  Nice! %s", __dirname );
}


//-------------------
var ORGNAME="org-asux";
var PROJNAME="org.ASUX.cmdline";
var OUTPFILE=os.tmpdir() + "/org.ASUX-setup-output-" + process.pid + ".txt";
if (process.env.VERBOSE) console.log( 'OUTPFILE="'+OUTPFILE+'"' );

// Dont care if this command fails
// git pull  >/dev/null 2>&1
if (process.env.VERBOSE) console.log( ` OLD Working Directory was: ${process.cwd()}` );
EXECUTESHELLCMD.result ( "git pull --quiet", function( __dirname, err, response ) {
	if(!err){ console.log(response); }else { console.err(err); }
});

###--------------------
fs.access( './cmdline', function(err) {
	if (err && err.code === 'ENOENT') {
        fs.mkdir(myDir); //Create dir in case not found
        console.log( 'Hmmmm.   1st time ever!?   Let me complete initial-setup (1min)...\n\n');
	  var gitpullcmd = `git clone --quiet https://github.com/${ORGNAME}/${PROJNAME}`;
	  console.log( gitpullcmd );

        EXECUTESHELLCMD.result ( gitpullcmd, function( __dirname", err, response ) {
		if(!err){ console.log(response);
		}else {
			fs.writeFile( OUTPFILE,  err, (err2) => {
				if (err2) {
				    console.error(`Internal error: Please contact the project owner, that: Unable to write to '$OUTPFILE'`);
				} else {
				    /* console.log("Successfully wrote 2 File."); */
				    console.error(`Internal error: Please contact the project owner, by uploading the contents of the file '$OUTPFILE'`);
				} // if err2
			  } // callback within fs.writeFile
			); // fs.writeFile
		} // if-else !err
        });
//!!!!!!!!!!!!!!!!!!!!!!!!! Make a function that allows EVERY EXEC-CMD to benefit

	   fs.rename( oldFN, newFN, function (err) {
		if(!err){ if (process.env.VERBOSE) console.log( `successfully renamed $oldFN --> $newFN` ); }else { console.err(err); }
	   });
	   // EXECUTESHELLCMD.result( `mv ${PROJNAME} cmdline`, function( __dirname, err, response ) {
	   //	if(!err){ if (process.env.VERBOSE) console.log(response); }else { console.err(err); }
	   // });

	}else{ // ok!  ./cmdline folder exists
	   if (err && err.code != 'ENOENT') { // well it exist and we have an error code!
		console.error( 'Internal error: Please contact the project owner, with this detail about "./cmdline" :%s', $err);
		process.exit(21);
	   } else { // No issues accessing the folder
		EXECUTESHELLCMD.result( 'git pull --quiet', function( "./cmdline", err, response ) {
		   if(!err){ if (process.env.VERBOSE) console.log(response); }else { console.err(err);  process.exit(21); }
		});
	} // if-else err & err.code
}); // fs.access

//--------------------
// If there are spaces inside the variables, then "$@" retains the spaces, while "$*" does not

// ./cmdline/asux $@
var runOrgASUXCmdLine = require( __dirname + "/cmdline/asux.js");
// runOrgASUXCmdLine.functionName( params, callBackFn( __dirname, err, response ) {
//	if(!err){ console.log(response); }else { console.err(err); process.exit(err.code); }
//});

process.exit(0);

#EoScript

`