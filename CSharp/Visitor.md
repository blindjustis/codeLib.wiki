# Visitor Pattern
## option (1) use an interface

    void Main()
    {
        var x = new X();
        var p = new Processor();
        x.Dispatch(p).Dump();
    }

    public interface IVisitor<T>
    {
        string Visit(T t);
    }

    class Processor : IVisitor<X>, IVisitor<Y>
    {
        public string Visit(X x)
        {
            return x.DoStuff("Method X");
        }
        
        public string Visit(Y y)
        {
            return y.DoOtherStuff("Method Y");
        }	
    }

    public interface IA<T>
    {
        string Dispatch(IVisitor<T> visitor) ;	
    }

    class X : IA<X>
    {
        public string Dispatch(IVisitor<X> visitor) 
        {
            return visitor.Visit(this);
        }
        
        public string DoStuff(string s) { return s + " from X";}
    }

    class Y : IA<Y>
    {
        public string Dispatch(IVisitor<Y> visitor) 
        {
            return visitor.Visit(this);
        }
        public string DoOtherStuff(string s) { return s + " from Y";}
    }

##option (2) base class

    void Main()
    {
        var x = new X();
        var p = new Processor();
        x.Dispatch(p).Dump();
    }

    public interface IVisitor<T>
    {
        string Visit(T t);
    }

    class Processor : IVisitor<X>, IVisitor<Y>
    {
        public string Visit(X x)
        {
            return x.DoStuff("Method X");
        }
        
        public string Visit(Y y)
        {
            return y.DoOtherStuff("Method Y");
        }	
    }

    public abstract class A<T>
    where T : class
    {	
        public string Dispatch(IVisitor<T> visitor) 
        {
            return visitor.Visit(this as T);
        }	
    }

    class X : A<X>
    {
        public string DoStuff(string s) { return s + " from X";}
    }

    class Y : A<Y>
    {
        public string DoOtherStuff(string s) { return s + " from Y";}
    }