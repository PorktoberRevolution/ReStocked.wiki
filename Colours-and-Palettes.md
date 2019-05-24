# Diffuse Colour Usage
The Restock Colour Palette is used for pretty much everything in the mod. An Adobe shared palette can be found [here](http://adobe.ly/2sd1StQ). Unfortunately I have polluted it with some other Near Future Suite items but still relevant. 

Our colour choice should be broken down primarily using two choices: **Roles** and **Manufacturers**. Additionally, care should be given to **Special Surface Types** which can affect colour choice, particularly when looking at KSP post-1.4 variants. 

## Roles
Generally our parts should use colour to advertise their role. Though most parts sit with a uniform grey/white colour scheme, highlights are used to add visual interest in a number of categories. Here are some examples

### Batteries and Electrical Parts

Typically batteries will have a specific ![][battery-black] housing and use ![][battery-yellow] for highlights. They should indicate their charge using a bright green LED.

High power electrical parts should usually use ![][red-wire] and ![][blue-wire] to tie them together with other electrical majority parts. 

### Crewed Parts

Typically crewed parts will have a ![][pj-white] base, or a ![][pj-grey] base if made of exposed metal. Their consistent colour element will be windows, which must be ![][window-teal].

### Xenon Parts

Electric propulsion parts have a call-out ![][xenon-yellow] but should also incorporate the Electrical colour elements in the form of wiring. 

### Probe Cores

Probe cores are usually monochrome, and sport a single specific ![][probe-tag] nameplate. Drone cores also incorporate circuit board in Circuit Board Green and common computer elements in ![][pj-black]

Probe cores, drone cores and reaction wheels can all share emissive red LED illumination.
### Reaction Wheels

Reaction wheels are a good example of using the ![][control-wire] color for wiring highlights. They share a base palette of ![][pj-black] and ![][pj-grey] painted exteriors

### Engines

In general engines sit with a set of greys, with particular tones typing together features such as ablative nozzles between several different engines. Engine highlights are tied to manufacturers. 

## Manufacturers
Where Role doesn't provide enough distinction (eg. between fuel tanks, liquid fuel engines, etc), we can resort to Manufacturer differentiations. In this case we give all parts built by a given manufacturer a certain look and feel, and a typical colour scheme. Manufacturers we use include:
### Jeb's Junkyard
Base of ![][pj-grey] and highlights of ![][jebs-yellow]. Hull sheeting (eg tanks) in ![][pj-white] and ![][pj-grey]
### Rockomax Conglomerate
Base of ![][pj-grey] and highlights of ![][rockomax-orange]. Hull sheeting (eg tanks) in ![][pj-grey]
### Kerbodyne
Base of ![][pj-grey]. Hull sheeting (eg tanks) in ![][pj-white]. Hull highlights in ![][rockomax-orange].

## Special Surface Types

### Dark Grey/Orange

The KSP 1.4+ era introduced us to the misnamed Dark Grey/Orange surface variant type. In Restock we will capture this using the combination of ![][soviet-grey] and ![][rockomax-orange] regardless of actual manufacturer. 

### Spray-On Foam Insulation

Certain tanks and recreate the space shuttle's external tank/Delta IV rocket's iconic orange insulation and are baselined to use ![][sofi-orange]. Though this is a layered effect, it should generally terminate with an approximately ![][rockomax-orange] color for consistency. Highlighting and panels on the surface use ![][sofi-yellow] as a base

# Specular Usage

Specular level is used in Restock primarily to differentiate surface material types. Most Metal objects should have a base specular level of `RGB: 166, 166, 166`, and most painted surfaces at `RGB: 64, 64, 64 `. Variability should be used to simulate surfaces more precisely. 

[rockomax-orange]: https://img.shields.io/static/v1.svg?label=&message=Rockomax%20Orange&color=D88342&style=flat-square
[soviet-grey]: https://img.shields.io/static/v1.svg?label=&message=Soviet%20Grey&color=494D49&style=flat-square
[jebs-yellow]: https://img.shields.io/static/v1.svg?label=&message=Jebs%20Yellow&color=B18B1B&style=flat-square
[pj-white]: https://img.shields.io/static/v1.svg?label=&message=Porkjet%20White&color=C7C7C7&style=flat-square
[pj-grey]: https://img.shields.io/static/v1.svg?label=&message=Porkjet%20Grey&color=707070&style=flat-square
[pj-black]: https://img.shields.io/static/v1.svg?label=&message=Porkjet%20Black&color=2D2D2D&style=flat-square
[nuclear-yellow]: https://img.shields.io/static/v1.svg?label=&message=Nuclear%20Yellow&color=C78C40&style=flat-square
[control-wire]: https://img.shields.io/static/v1.svg?label=&message=Wire%20Yellow&color=B08D43&style=flat-square
[blue-wire]: https://img.shields.io/static/v1.svg?label=&message=Wire%20Blue&color=333C72&style=flat-square
[red-wire]: https://img.shields.io/static/v1.svg?label=&message=Wire%20Red&color=723333&style=flat-square
[probe-tag]: https://img.shields.io/static/v1.svg?label=&message=Probe%20Blue&color=567987&style=flat-square
[battery-black]: https://img.shields.io/static/v1.svg?label=&message=Battery%20Black&color=171717&style=flat-square
[battery-yellow]: https://img.shields.io/static/v1.svg?label=&message=Electrical%20Yellow&color=D9B358&style=flat-square
[xenon-yellow]: https://img.shields.io/static/v1.svg?label=&message=Xenon%20Yellow&color=CEAC5C&style=flat-square
[window-teal]: https://img.shields.io/static/v1.svg?label=&message=Window%20Teal&color=567987&style=flat-square
[sofi-yellow]: https://img.shields.io/static/v1.svg?label=&message=SOFI%20Yellow&color=B1773C&style=flat-square
[sofi-orange]: https://img.shields.io/static/v1.svg?label=&message=SOFI%20Orange&color=AB6432&style=flat-square
