# UI

UI docs here

[To Sub Page 1](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Ui-Sub-Section-1)


### Slider - [Oscar Wilkinson]

The slider class is purely for seperating the slider values and calculations for how much a sprite will move based on the percent change.
It contains two functions, that is not the constructor function, that will either give a float value on how much the slider sprites position will change, or give the current percent of the slider.

    float updateSlider(const int perc_change, const float window_res_x);
    int getPercent() { return curr_slider_percentage; };


	float UISlider::updateSlider(const int perc_change, const float window_res_x)
	{
		curr_slider_percentage += perc_change;
		if (curr_slider_percentage > 100)
		{
			curr_slider_percentage = 100;
		}
		else if (curr_slider_percentage < 0)
		{
			curr_slider_percentage = 0;
		}
		float position_change = (curr_slider_percentage - prev_slider_percentage) * slider_scale * window_res_x / base_window_res_x;
		prev_slider_percentage = curr_slider_percentage;
		return position_change;
	}

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Scott Knapp