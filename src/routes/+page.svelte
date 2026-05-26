<script>
	import { p5 } from '@sveltecraft/p5-svelte'
	import IndestLabs from '$lib/components/IndestLabs.svelte'

	let theSpace
	let theDensity
	let theEntity
	let amplitudes
	let elementsOfChange
	let thePseudoSymmetry

	function setup() {
		let canvas = createCanvas(600, 600)
		// canvas.style('box-shadow', '0px 0px 18px 10px rgba(255, 255, 255, .7)');
		canvas.style('box-shadow', '0px 0px 18px 10px rgba(0,0,0, .7)')
		// description
		// whatIsThis()
		theSpace = random(width / 20, width / 10)
		theDensity = int(random(200, 400))
		theEntity = []
		amplitudes = random(width / 5, width / 3)
		elementsOfChange = [random(3, 10), random(3, 10)]

		for (let i = 0; i < theDensity; i++) {
			theEntity.push(new PartsOftheEntity())
		}
		angleMode(DEGREES)
		thePseudoSymmetry = random([7, 8, 9, 10, 11, 12])
	}

	function draw() {
		translate(width / 2, height / 2)
		rotate(-frameCount / 10)

		// old background
		// background(20, 70, 80, 10);

		// Calculate smoothly shifting values using frameCount
		let r = map(sin(frameCount * 0.02), -1, 1, 0, 55)
		let g = map(cos(frameCount * 0.03), -1, 1, 0, 55)
		let b = map(sin(frameCount * 0.04), -1, 1, 0, 150)

		background(r, g, b, 10)
		// change the entire html page to almost match the background color of the canvas
		document.body.style.backgroundColor = `rgb(${r}, ${g}, ${b})`

		for (let k = 0; k < thePseudoSymmetry; k++) {
			for (let i = 0; i < theEntity.length; i++) {
				push()
				rotate((180 / thePseudoSymmetry) * k)
				theEntity[i].flow()
				pop()
			}
		}
	}

	class PartsOftheEntity {
		constructor() {
			this.x = random(-theSpace, theSpace)
			this.y = random(-height / 1.5, height / 1.5)
			this.l = random(width / 100, width / 20)
			this.tFactor = random(0.001, 0.2)
			this.light = color(random(200, 250), random(240, 255), 255, random(2, 30))
		}
		flow() {
			stroke(this.light)
			noFill()

			beginShape()
			for (let i = 0; i < this.l; i++) {
				vertex(
					this.x +
						amplitudes *
							cos(this.y + i) *
							sin(this.y / elementsOfChange[0] + i / elementsOfChange[0]) *
							cos(i * 2) -
						50 * sin(i / elementsOfChange[1]),
					this.y + i
				)
			}
			endShape()

			if (this.y >= height / 1.5) {
				this.y = -height / 1.5 - this.l
			} else {
				this.y += this.tFactor
			}
		}
	}

	// function whatIsThis() {
	// 	describe(
	// 		'rotational symmetry of water-like lines moving from half of the mandala-like structure and the other parts runing two. The flow is curved like a river when followed, but is lost with some of the blur from transparency. The background is dark teal and the flow-lines are white but with light teal variations. The center pulses with star-like structure with and ebb and flow feel that almost makes the canvas move. '
	// 	)
	// }

	function handleInteraction() {
		// reset basic variables
		theSpace = random(width / 20, width / 10)
		theDensity = int(random(200, 500))
		theEntity = []
		amplitudes = random(width / 5, width / 3)
		elementsOfChange = [random(3, 10), random(3, 10)]

		for (let i = 0; i < theDensity; i++) {
			theEntity.push(new PartsOftheEntity())
		}
		angleMode(DEGREES)
		thePseudoSymmetry = random([7, 8, 9, 10, 11, 12])
	}
</script>

<div
	{@attach p5({ setup, draw })}
	role="button"
	onkeypress={handleInteraction}
	onclick={handleInteraction}
	tabindex="0"
></div>

<IndestLabs />
