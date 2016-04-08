`private function startPacking():void
		{
			var mult:uint = 0xFF;
			var bitmapWidth:int = 0;
			var bitmapHeight:int = 0;
			var maxLinHeight:int = _imageStack[_imageStack.length-1].bitmap.height;
			while(_imageStack.length != 0)
			{
				var bitmapImage:BitmapImage = _imageStack.pop();
			//	trace(bitmapImage.name + " = " + bitmapImage.bitmap.width);
				if(bitmapWidth + bitmapImage.bitmap.width >= MaxWidth)
				{
					_imageStack.push(bitmapImage)
					if(searchFit(MaxWidth - bitmapWidth))
						continue;
					bitmapImage = _imageStack.pop();
					bitmapHeight += maxLinHeight;
					bitmapWidth = 0;
					maxLinHeight = bitmapImage.bitmap.height;
				}
				if(bitmapHeight + bitmapImage.bitmap.height > MaxHeight)
				{
					trace("너무 큼");
					break;
				}
				_packedBitmapData.merge(bitmapImage.bitmap.bitmapData, bitmapImage.bitmap.bitmapData.rect, new Point(bitmapWidth, bitmapHeight),mult,mult,mult,mult);
				bitmapImage.x = bitmapWidth;
				bitmapImage.y = bitmapHeight;
				_imageQueue.push(bitmapImage);
				bitmapWidth += bitmapImage.bitmap.width;
				if(_packedBitmapDataWidth < bitmapWidth)
					_packedBitmapDataWidth = bitmapWidth;
				_packedBitmapDataHeight = bitmapImage.y + maxLinHeight;
			}
			
			function searchFit(fitWidth:int):Boolean
			{
				trace("서치함");
				for(var i:int = _imageStack.length-1; i >= 0; i--)
				{
					if(_imageStack[i].bitmap.width < fitWidth)
					{
						var bitmapTemp:BitmapImage = _imageStack.removeAt(i);
						_imageStack.push(bitmapTemp);
						return true;
					}
				}
			//	trace("false");
				return false;
			}
		}`