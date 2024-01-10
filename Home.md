vegpatch-management-service

**Problem Statement**
Food from supermarkets and other stores, and water from the water companies, has been found to contain high levels of BPA, which impacts natural hormones, with an effect on energy levels, stamina, mood, etc.. A reliance on store-purchased good would mean one is at their mercy, having to eat mostly processed food, high chemicals and micro-plastic particles. Further, almost all store-purchased food stock is high in sugar, which rather defeats the point of any exercise/fitness efforts, and brings a risk of diabetes, cancer, etc.. Primarily, be beneficial to eat more fresh vegetables than biscuits, etc., and preferably not those grown on mass by corporate farming enterprises, who coat them in pesticides known to cause serious health issues.

**Aim**
To eat more healthily, including home-grown tastier veggies, and in the spirit of a circular economy, recycle old food stock.

**Objectives**
* Re-utilise waste (reduce muda), e.g. if a potato has eyes, use it to grow more potatoes, rather than bin it.
* Risk management (plant livelihood): Ensure plants are well-watered. With the fast pace of life, e.g. commuting, family commitments, etc., there is a risk that a plant may not be nourished.

**High-level Plan**
* Raspberry Pi to run the Vegpatch Management Service.
* Will be written as a Python app/microservice, deployed to the Pi, but with endpoints so a UI can present the statuses.
* A dashboard within in Angular (re-utilise the components/design system and BlockGraph UI factory created for the Luke Jones personal portfolio.) Have a graph of moisture over time, with indicators of when watered; and another of temperature over time (hour/day/month views, etc..)
* Deploy also as a mobile app for my iPhone.
* Build this without hardcoding, etc., but dynamic, with user defined in a config file, or database, so that it could hypothetically be used for other purposes, e.g. different users/if some fortunate person (unlikely with the soaring house prices!) has more than one veggie patch, or has a sensor on each of their pot plants (be preferable if these were bluetooth, to avoid a mess of wires, but then likely be synchronisation issues.)
* A moisture sensor can be utilised to check if the soil is dry / the plants need watering.
* A mechanism to release water from a small water butt raised on blocks, etc. so as to be gravity fed (which can be linked to the mains with a top-up valve, similar to that in a bathroom cistern.)
* Real-time Danger alert: A temperature sensor to warn of frost risk, so that the plants can be covered for protection. 
* A basic UI
* The plants could be fed with filtered water (though not necessarily de-ionised, because they need the minerals.)