## 🇵🇪 Day 1

![Day 1 Challenge](../../img/day1/main.jpg)

The photo had quite a lot of information so I decided to give myself an extra challenge and not use reverse image search for this challenge.

First thing I see is Spanish language, sign with crossed-out "E" and cheap buildings, which suggests that we are in Latin America. It's easy to notice the plate on the red car on the right. The plate is easily identifiable as Peru, and after verifying it on [worldlicenseplates.com](http://www.worldlicenseplates.com/world/SA_PERU.html), I am sure the photo was taken in Peru.

<div align="center">
  <img src="../../img/day1/peru_plate.png" width="500" alt="Peru car plate">
</div>

Using the [Wikipedia article about Peruvian plates](https://en.wikipedia.org/wiki/Vehicle_registration_plates_of_Peru) and the fact that the plate starts with "B", I narrowed down the search to Lima, the capital of Peru.

In the background of the photo, there are mountains. It is clearly a sunset or sunrise, but I assumed it is a sunset based on vibes. As we know, sun is setting on the West, which means, based on the shadows on the mountains, that we are looking in approximately South.

Moreover, we see some POIs in the picture, specifically a pharmacy on the left and a big white building in the background (probably some sports center or stadium):

<div align="center">
  <table>
    <tr>
      <td><img src="../../img/day1/pharmacy.png" width="200" alt="Pharmacy"></td>
      <td><img src="../../img/day1/white_building.png" width="200" alt="White building in the background"></td>
    </tr>
  </table>
</div>

So, what do we have?
- We are in Peru, probably in Lima
- We need to find a hilly place, with a downhill street facing approximately South
- The spot in the photo is near a pharmacy, and there is a big white building down the street

I began my search in Lima. The city is very big, and mostly flat, which is not what we are looking for. There is really only one area where our place can be: San Juan de Lurigancho. However, after exploring the district for about half an hour, I could not find any places even similar to the one we are looking for. The district, in particular architecture and roads, was very different from the photo and looked way poorer than the place that we are searching for.

<div align="center">
  <img src="../../img/day1/San_Juan_de_Lurigancho.png" width="700" alt="San Juan de Lurigancho street example">
</div>

So, I concluded that the car's plate was a false lead and the photo was not actually taken in Lima, and it was just a coincidence that a car registered in Lima drove by.

I assumed that there aren't many rich cities in Peru, so one Google Search should help me get some ideas of cities where the place can be located:

<div align="center">
  <img src="../../img/day1/google_search.png" width="500" alt="Google Search for rich Peruvian mountain city">
</div>

So I started with **Cusco**, and the city already looked way better and more similar to the place we were looking for - there are mountains all around and it is a hilly city!

I used [Bellingcat OpenStreetMap search](https://osm-search.bellingcat.com/) with the following three parameters on a maximum distance of 500-meters in between:
- Sport site (`sport` is not `null`)
- Pharmacy
- 1-lane road

Only 47 results popped up. It is easy to check every result by hand keeping in mind that we need a white building and a road heading south nearby. And, luckily, I found a promising place!

<div align="center">
  <img src="../../img/day1/promising_location.png" width="500" alt="Promising location">
</div>

After going just a bit north up the road, I found [the location](https://maps.app.goo.gl/ddUNbH4i7JuhH3Pd6) in the photo!

<div align="center">
  <img src="../../img/day1/found_location.png" width="700" alt="Location from the picture">
</div>

---

Coordinates of the found square on the Bellingcat map: `-13.5152, -71.9693`