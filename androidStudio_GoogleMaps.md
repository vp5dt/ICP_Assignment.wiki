## Welcome to the ICP_Assignment5 wiki!

>  Name : Venkata Bhavesh Reddy Polareddy

>  ClassId: 28

>  LabId : 7-1

> Mail-ID : vp5dt@mail.umkc.edu

>  Professor: YugYung Lee

GitHub Link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP5

This Assignment is about creating android app that Uses Maps API and display current location:-

Code Snippet:
`public void onMapReady(GoogleMap googleMap) {
        mMap = googleMap;
        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED && ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
        }
            locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
            System.out.println("locationManager"+locationManager);
            Location location = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);
            //get the latitude and longitude from the location
            double latitude = location.getLatitude();
            double longitude = location.getLongitude();
            String lat = String.valueOf(latitude);
            Log.d("latitude --> ", lat);
                    /* get the location name from latitude and longitude */
            Geocoder geocoder = new Geocoder(getApplicationContext());
            try {
                List<Address> addresses =
                        geocoder.getFromLocation(latitude, longitude, 1);
                String result = addresses.get(0).getSubLocality() + ":";
                result += addresses.get(0).getLocality() + ":";
                result += addresses.get(0).getCountryCode();
                LatLng latLng = new LatLng(latitude, longitude);
                mMap.addMarker(new MarkerOptions().position(latLng).title(result));
                mMap.setMaxZoomPreference(20);
                mMap.moveCamera(CameraUpdateFactory.newLatLng(latLng));
            } catch (IOException e) {
                e.printStackTrace();
            }
    }`
## Screenshots of Output:-

**Screenshot of Main Page:-**
![mainpage](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP5/documetation/mainpage.png)

**Screenshot of Output1:-**
![mapspage](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP5/documetation/maps.png)

**Screenshot of location Page:-**
![location](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP5/documetation/location.png)

## References:-
[1]. https://developers.google.com/maps/

[2]. https://developers.google.com/maps/documentation/android-api/start

Technical Partner Github Link:-https://github.com/sunnyvineethreddy/ASE_ICP5/

Techincal Partner Wiki Link:-https://github.com/sunnyvineethreddy/ASE_ICP5/wiki