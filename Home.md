Welcome to the WTWaveProgress wiki!

    self.waveProgress=[[WTWaveProgress alloc]initWithFrame:CGRectMake(self.view.bounds.size.width/2-100, 110, 200, 200) AndProgress:0.0f AndWaterColor:[UIColor blueColor]];
    [self.waveProgress setRangeValue:5.0f];
    [self.waveProgress setSpeedValue:1.0f];
    [self.waveProgress setWaterColor:[UIColor cyanColor]];
    [self.waveProgress setBordColor:[UIColor redColor]];
    [self.view addSubview:self.waveProgress];