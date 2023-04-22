# UI

UI docs here

[To Sub Page 1](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Ui-Sub-Section-1)

[To Graph View](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Graphview-tdd)

[To Slider](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Slider-tdd)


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

The only extra setup required for sliders to be used in any class / ui window is to 'link' them with an image, which will often have another image to represent the whole slider bar. The slider class is implemented by making a new instance, often used in a vector which has its index matching with the images index. This can then be utilised in two lines.

    void updateSlider(int slider_index, int perc_change)
    {
        // Update position of slider handle
        Vector2 new_pos = Vector2(sliders[slider_index]->updateSlider(perc_change, window_res.x), 0) + image_vec[2 * slider_index + 1]->GetPos();
        image_vec[2 * slider_index + 1]->SetPos(new_pos);
    }

These function can be called anywhere within the code of the class it is situated in, but all classes use this within the ReceiveEvents function as the UI buttons are the primary method of impacting sliders.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Scott Knapp