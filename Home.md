Welcome to the test wiki!
function startTimer(duration, display) {
	var timer = duration, minutes, seconds;
	var isStart = true;
	setInterval(function () {
		if(isStart){
			minutes = parseInt(timer / 60, 10)
			seconds = parseInt(timer % 60, 10);

			minutes = minutes < 10 ? "0" + minutes : minutes;
			seconds = seconds < 10 ? "0" + seconds : seconds;

			display.textContent = minutes + ":" + seconds;

			if(--timer < 0)
			{				
				isStart = false;
			}
			
		}		
	}, 1000);
}
http://jsfiddle.net/MAazv/

